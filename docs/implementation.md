# alive-next: Implementation

This document says how `docs/design.md` is built: languages, project layout, the native binary, state on disk, the certificate checker, and the build system. Where this document and design.md overlap, design.md defines *what* and this document defines *how*.

## Language split

One rule draws the boundary: does it need LLVM?

- **TypeScript** (on the Pi agent framework, https://github.com/earendil-works/pi, run with **bun**) owns everything stateful: the goal tree, the program store, transactions, the tool definitions the agent sees, drivers for external binaries, trajectory logging, and certificate assembly. All of it is tier 2 (untrusted for soundness), so keeping it in the agent-side language costs nothing. [agent.md](./agent.md) is how the agent is wired to Pi.
- **C++** owns everything that touches LLVM, packaged as one stateless binary, `llops`. IR text in, IR text or JSON facts out. No state between calls.

## Repository layout

```
alive-next/
  docs/                 system specifications: design.md, implementation.md, llops.md, agent.md, revive.md
  llops/                stateless C++ LLVM toolbox (CMake)
    src/                IR validation, outlining, inlining, edits, and test harness synthesis
    test/               llops integration tests (llops_test.py), and tests against alive2 (trust_test.py)
  engine/               interactive validation framework (TypeScript on Bun)
    core/               session lifecycle, state (goals, store, steps, strengthen), and toolchain drivers
    agent/              Pi agent harness, interactive TUI, and proof tactic tools
    revive/             proof searcher without a model
    cert/               certificate package and manifest assembly
    examples/           worked proof scenarios and validation benchmarks
    test/               engine unit and integration tests
  kernel/               standalone certificate checker (check.py)
  scripts/              standalone utilities (visualize.py, depman.sh)
  Makefile              build, dependency, and test entry points
```

## llops: the native binary

Named after lli/llc/llubi. One binary, subcommands, invoked process-per-call with JSON over stdin/stdout. Parsing a module costs milliseconds while alive2 calls cost seconds to minutes, so a persistent server mode is not worth its complexity until profiling says otherwise.

[llops.md](./llops.md) is the contract: what each subcommand takes and answers, the shape a program has to have, how a request names a value, and what every error code means.

Constraint: llops builds against the toolchain's LLVM, the one alive-tv and llubi are built against, so the IR dialect it edits is the dialect they parse. It is part of the toolchain, and `make install-deps` builds it last.

### Attributes and outlining

alive2 checks a function's attributes only against that function's own instructions. A cut or a window moves instructions into a new function, which llops gives no attributes: the outer keeps every attribute the original function had and declares the new function without any. Moving instructions out of a function therefore needs care, because an attribute that limits what the body may do, such as `memory(none)` or `readonly`, no longer applies to them. A program whose function has such an attribute is neither cut nor narrowed. `llops validate` lists these attributes as `body_attrs`, and the kernel fails a certificate that cuts or narrows such a program.

`llops/src/attrs.h` and `attrs.cpp` list every attribute alive2 reads on a function, its parameters and its return value, and llops follows that table wherever it looks at an attribute. Like alive2, llops ignores any other attribute on the function or its return value, and a captures attribute other than `captures(none)` on a parameter. Any other attribute on a parameter puts the program outside the shape, as alive2 refuses to check such a function. The attributes alive2 ignores do not count when `reshaped` and `respected` compare two modules.

## External checkers

alive-tv and llubi are separate binaries, built by `make install-deps` into the toolchain and found there by the layout below. TS drivers wrap them, and every invocation is recorded verbatim (argv, flags, timeout) in the trajectory, so replay runs exactly what ran. llubi needs a small driver shape: run one function with given argument values and initial pointed-to memory, report return value, final observable memory, and UB events. If llubi does not support this directly we wrap it (the wrapper lives in llops/ or as a llubi patch, decided at integration time).

alive-tv is run with the SMT timeout and `--disable-undef-input` (since `undef` is not supported in modern LLVM), with the unroll factor for a pair that loops, and nothing else. That timeout bounds one query rather than the process, so a check has a wall clock of its own: the budget again, with at most half a minute of grace, so that a check asking for three seconds cannot cost thirty. A process stopped by that clock is reported as unknown rather than as an error, because a checker we killed says nothing about the pair, while a checker that failed says something about the toolchain.

Parameter definedness and poison guarantees are stated directly in the IR: a function parameter carrying `noundef` is guaranteed to not be poison, while a parameter without `noundef` may be poison. A callee's interface is proved defined at the cut by strengthening, which certifies an assume in the caller before putting the same attribute on the parameter.

## State on disk

A run lives in one session directory:

```
sessions/<id>/
  trajectory.jsonl      append-only source of truth
  store/<sha256>.ll     content-addressed programs, canonical text
  certificate/          produced only on a verdict
  tmp/                  the files a checker reads while it runs
```

- **Store**: every program version is canonical text (as printed by `llops canon`) stored under its sha256. Filename equals hash, so integrity verification on load is free. This is the isolation guarantee from design.md: agent `bash`/`python` scratch work runs in a separate working directory under a bubblewrap sandbox ([agent.md](./agent.md) has the confinement), so neither the store nor `tmp/` can be written from it; a store that is tampered with anyway is detected on the next load.
- **Goal tree**: not stored separately; it is derived state, rebuilt by replaying the trajectory. One source of truth, nothing to drift.

Reading is a move like any other. `status` answers with the tree, each goal's status and heads, the transaction if one is open, and the budgets the run resolved to, and names no program text. The agent reads those budgets rather than finding them by running out of one, and `start` records them beside the configuration they came from, since a configuration that names no timeout still produces the ones a run spends. A check reports the budget it ran on, and says so when the cap cut down what was asked for. `show` answers with one goal and the text of both sides, each side also listing every program it has been. `program` answers with any of those, by the name the tree gave it or by its hash.

A program's value references are the program's own, so a caller reads a side before addressing anything in it: `begin` answers with the body it opened on, an applied edit with the body as it now stands, and a refused edit with the body it refused, where the reference it could not find was meant to point.

`revert` moves a side's head back to a program that side has been. The later steps stay in the log, unused, and any proof they carried is undone with them. It refuses a program the side has never been, the head itself, a side with a transaction open on it, and a program older than one a strengthen put there.

## trajectory.jsonl

One JSON object per line, appended synchronously by the framework's tool wrapper. The agent cannot skip, reorder, or rewrite entries; faithfulness is enforced by who holds the pen. Entries are flushed per event so a crash preserves an honest prefix, and each line carries the sha256 of the previous line, making the file a hash chain and tampering evident.

Event kinds:

- `start`: root program hashes, config snapshot, versions (LLVM, alive2, llubi, model), timestamp.
- `message`: every agent turn, verbatim.
- `tool_call` / `tool_result`: name, args, full result, duration; programs referenced by store hash rather than repeated, whether the move created one or only read it.
- `framework`: actions the framework takes on its own (the start check, a budget spent, a compaction), with outcomes.
- `verdict`: final outcome plus certificate path if one was produced.

## The agent

`engine/agent/` is the one part of the engine that drives a model, and nothing verification-critical is in it: a bug here spends tokens and produces no proof, and cannot produce a wrong one. `bun run agent a.ll b.ll` proves one pair with the configured model, writing the session directory an example writes.

The tool surface is stated rather than discovered. Pi's defaults are dropped, the allowlist names every tool that exists, ours arrive as custom tools, and the resource loader is told to read no extensions, skills, prompts, themes or context files from the machine, so what a run can do is what `agent.ts` says and not what is installed beside it. Tools run sequentially, because they mutate one goal tree. The shell and the file tools are built for the run's scratch directory (`tools/sandbox.ts`).

The loop stops on a verdict or on the budget. A tool that settles the root sets Pi's `terminate` hint, and the same test runs again after the turn, since Pi honours the hint only when every result in a batch carries it. The budget is `--max-steps` and `--max-seconds`, unbounded when neither is given, and running out is not a failure: "unknown" is one of the three outputs.

`bun run agent` opens Pi's TUI, where the model and the thinking level are also steered, and nothing else draws a run. Drawing belongs to the entry point: `agent.ts` builds a session runtime and draws nothing, so a caller with its own screen can draw the same events, and one with no screen drives `createAgent`'s `prove` instead.

What the model said reaches `trajectory.jsonl` as `message` entries and compaction as a `framework` entry. Its tool calls are already there, since every tool of ours writes itself through the session and Pi's own arrive inside the assistant message.

## Certificate package and check.py

A settled run writes one, into `<session>/certificate`: `programs/` named by content hash, `manifest.json`, and a copy of `kernel/check.py`. `make cert SESSION=sessions/<id>` builds it from a session that has already finished, and `make examples` writes one for each example it settles. `engine/cert/` assembles it from the trajectory: the goal tree says which pairs survived, the log says what certified each move, and what the run abandoned does not appear.

A verified run's manifest is a version, the verdict, the root goal, the toolchain `start` recorded, and one entry per goal:

- `start` and `end`, the pairs the goal began and ended with, as hashes.
- `steps`, in the order they happened. A `check` step names the side it moved, the hash it moved from and to, and under `by` the checker that answered: `alive2`, or the llops check `reshaped` or `respected`. A `rewrite` step names the same pair and, beside it, the rules llrwt ran and the invocation a replay reruns. An `unfold` step names the same pair. A `window` step is a narrowed check step: it names the same pair and, under `window`, the outlined function, the outer and two halves the narrowing produced, and any `preconditions` and `predicates` the halves were asked under. A `strengthen` step names the pair on each end and, under `by`, the steps or interposes that stand behind it, one per calling goal.
- `discharge`, either `check`, with the checker that answered under `by` as on a step, an `interpose` naming the program and the two children (`lhs` holds the goal's src and the program, `rhs` the program and its tgt), a `case` naming what it was split on, whether a parameter is poison or a comparison, and the two children (`holds` where it holds, `fails` where it does not), or a `cut` naming the outlined function, the two children, `src_alone` for an uncut tgt, under `slots` the positions of the callee's parameters that carry what a stack slot held on each side, and for a detached block a `detach` object: under `phis` the positions, in the block's order, of the callee's parameters that were its phis on each side, and the `hypothesis` its back edges call.

kernel/check.py needs Python, alive-tv, llubi for a counterexample alive-tv did not decide, llrwt for a proof that rewrites with pre-proved rules, and llops for the subcommands each needs. It takes their paths from the manifest, which records where the run found them and which LLVM each carried (llrwt records a version line instead, and the translators it ran under travel in each step's invocation); a path that is not there falls back to the name on PATH and an option overrides both. It reads a program only from a file whose name is its hash and whose text is `llops canon`'s output, and asks alive-tv only about one that `llops validate` says conforms and, unless a counterexample names an unroll factor, does not loop, since alive-tv answers a loop by unrolling it a bounded number of times. For a proof it verifies:

1. Connectivity: each step starts at the current head, and the steps add up to `end`.
2. Steps: rerun the checker the step names under `by`, in the direction the side implies, a src step forwards and a tgt step backwards. alive-tv must answer correct, and `llops reshaped` or `llops respected` must answer yes. A rule step instead reruns llrwt under the recorded rules, and an unfold step, allowed only on a half of a loop cut, reruns `llops unfold` with the cut's hypothesis and, in the outer, the callee's starting program.
3. Leaves: rerun the checker the discharge names on the pair the goal ended with, unless its two sides are the same program.
4. Windows: a narrowed step is rerun as the halves it was cut into. `llops inline` puts each half back into the outer they share, and the result, after `llops canon`, must equal the pair the step names, whose function must have no `body_attrs`. Then the small pair, under any preconditions proved before the outer's call, is asked in the direction the side implies.
5. Options: every check is run with `--disable-undef-input`, which encodes the no-`undef` model the whole proof is made under.
6. Cuts: `llops inline` the callee's starting program into the outer's, or `llops reattach` a detached one, with the cut's `slots`, `llops canon` it, and compare bytes against the parent's final pair, whose functions must have no `body_attrs`; `src_alone` leaves the tgt uncut, which must not name the callee, and takes no strengthening. The outlined function starts without attributes in both halves. Its declaration in the outer's final programs must match its definition in the callee's, every attribute included; that, with the outer's chain checked like any other and alive-tv showing that the callee's src keeps the function attributes and the return facts it gains, the latter in a step of their own and with its hypothesis returning them, is what a `strengthen` step rests on; in the outer, such a step gives the declaration only return facts one of the callee's own strengthenings showed. An entry predicate names only the callee's arguments and must be what its `by` step assumed before each call, after any unfold of the outer; that step also puts the parameter attributes on the declaration of the function called. A `hypothesis` is held to the same: it starts without attributes, ends declared as the callee is defined, and each entry predicate must also be what a `by` step in the callee's own src chain assumed before each call of it. That `by` step must start from the program the strengthening made, or the callee goal is interposed at the program the step would make, which then counts as the end of its src. A callee with a hypothesis takes no function attributes.
7. Interposed goals: the `lhs` child starts at the goal's src and the program, the `rhs` child at the program and the goal's tgt, and each is checked as a goal of its own, with no role and no loop.
8. Cases: each child must start at the pair llops makes of the goal's end pair for that child's case, after `llops canon`. For whether a parameter is poison, `holds` is the pair with `llops attrs` making it `noundef` and `fails` the pair after `llops poison`, which refuses a parameter that may be poison in part. For a comparison, each parameter it names must be `noundef` in the src's function, and `holds` is the pair with the comparison assumed at the function's start by `llops assume`, `fails` with its inverse. Each child is checked as a goal of its own, with no role and no loop.
9. Composition: the root is verified when every goal reached under it passed.

A refuted run's manifest is a version, the verdict, the root goal, the toolchain, the pair the run was asked about, the checker that refuted it, the input and unroll factor when the refutation named them, and what diverged. The pair is the root's first, not the one the run reached: a step may overshoot, so only the original pair is the translation. kernel/check.py puts the input into both programs with `llops instantiate` and asks alive-tv the same question again under `--disable-undef-input`, unrolling each loop as the manifest says. An `alive2` counterexample must be refuted again. A `llubi` one is confirmed by that refutation too, and rejected where alive-tv finds no divergence on a pair that does not loop; otherwise kernel/check.py wraps each side in a `llops harness` around the input, runs both under llubi, and decides for itself.

An executed replay takes the src's one run as what the src does on that input, so a src the harness names `differences` for is not run. Three rules settle it. A src with UB on the input allows every target, so it settles nothing, and a src observation that is poison allows any value there. A tgt with UB where the src returned is a refutation, and so is any other observation the two disagree on, poison in the tgt included. llubi runs with `--store-poison-is-ub=false`, so a store of poison poisons memory, as in LLVM.

The kernel reports what it ran in the shape alive2 reports a counterexample in: the error, the input one parameter per line, and what each side observed or the UB it hit. Which error it is comes from the first divergence: UB in the tgt is `Source is more defined than target`, a poison observation in the tgt is `Target is more poisonous than source`, and anything else is `Value mismatch`.

## visualize.py

`scripts/visualize.py`, Python standard library only. `python3 scripts/visualize.py sessions/<id>` reads a session directory and writes `session.html` beside its trajectory: no server, and the trajectory, every program a goal held and where each goal stood after each event are embedded in the page.

The timeline runs down the side, one line per move, with a tool call and its result on the same line. A switch per tool and per other event kind hides what is not being read, and arrow keys, a click or the scrubber move through it. Moving to a line selects the pair it is about: the one that move produced, or the one held by the goal it names.

The panel beside it draws the derivation at the selected event. A node is a pair a goal held, an edge is the move that led from one pair to the next, and a split branches into its two halves, each named for the move and its role, such as `cut(outline) callee` or `case holds`; a step a strengthen rests on names the function before whose calls it proves the contract. The edge carries the move's name and the side it touched, and clicking it goes to the event that made it; clicking the node it points at selects that pair without moving the timeline. A node is coloured by its goal's status while it holds that pair, green for proved, red for open, amber for split and doubled for refuted, and faded once the run has moved past it. A caret folds a subtree and says how many pairs it hides. Selecting a pair shows its two programs side by side, under a line naming the move that produced it: the goal, the tool, the side it touched, and the pair it came from. The side that moved shows what it was, an arrow, and what it became; the side that did not says so and is shown once. The event as it was recorded sits under them, alive2 output included.

It replays with a second copy of the fold `engine/core/state/goals.ts` applies. A session that records a verdict is checked against the verdict the fold reaches, and a mismatch is refused rather than drawn; an effect the fold cannot apply stops it, and the page says where. `python3 scripts/visualize_test.py` covers both, over sessions it builds.

## Configuration

One `config.jsonc` at the repo root; no config directory. The dialect is JSONC, JSON with comments and trailing commas, so the checked-in example can carry every option with a note on what it is for; nothing but the agent reads these files, and what a run records is the resolved configuration as plain JSON. The split between config, CLI, and tool arguments follows one rule: the config file describes the machine, the CLI describes the run, tool arguments describe the call.

- **`~/.pi/agent/`** (the machine, shared with `pi`): `auth.json` for credentials, kept `0600` and written by `/login`, which is the only thing that writes outside the checkout; `models.json` for providers the machine can reach; `settings.json` for personal defaults. Credentials stay outside the checkout because the agent is untrusted and its shell is sandboxed rather than free, so no part of the repository has to hold a key.
- **`.pi/`** (the project, in the repository, gitignored): `extensions/` declares the providers this checkout proves with, `settings.json` says which is the default. These are Pi's own project layer, so `pi` run in this repository reads the same files. A local server such as Ollama or vLLM is declared as an extension there, since Pi reads models from one file per machine and has no project counterpart; [agent.md](./agent.md#configuration) shows how.
- **config.jsonc** (machine-local, gitignored; `config.example.jsonc` checked in, and read in its place when there is no config.jsonc): the `toolchain` directory the binaries were built in, `deps/` by default, and the default timeouts. Stable across runs, different on every machine. A section it does not carry is an error rather than a setting that does nothing.
- **CLI**: per-run facts: the LHS/RHS inputs, the session directory, `--max-steps` and `--max-seconds`, and `--model`, `--provider` and `--thinking`, which resolve through Pi's own `resolveCliModel` so a reference means here what it means in `pi`.
- **Tool arguments**: per-call knobs the agent owns, like the `check` timeout; config supplies only the default and a cap.

`engine/core/config.ts` carries the toolchain and the timeouts, and nothing that belongs to the agent: what bounds a model is a per-run choice, so `engine/agent/budget.ts` takes it from the command line.

This split is purely ergonomic, never a correctness question: `start` snapshots the fully resolved configuration, every assistant message the trajectory records names the model that produced it, and the certificate manifest records exact invocations.

## Build system

The `Makefile` is the entry point and owns nothing else: it names targets and delegates. One component, one pair of targets, so `make llops` builds llops and `make test-llops` tests it, and a component added later brings its own pair. `make test` runs every suite, and `make help` lists the lot.

- `llops/`: CMake with `find_package(LLVM)`. `make llops` configures into `<toolchain>/llops/build` against the toolchain's LLVM and builds there, so which LLVM a binary belongs to is visible from where it sits.
- `engine/`: bun throughout: `bun install`, `bun run`, `bun test`. Bun runs TypeScript directly, so there is no build step and `make engine` is the typecheck, `tsc --noEmit`.
- `scripts/`: plain Python, standard library only at runtime. The environment uv builds is for the dev tools, not for these.

`TOOLCHAIN` is the one location knob: `JOBS=` sets build parallelism and `BUILD_TYPE=Debug` switches the llops build, and that is the whole list. `make clean` removes the llops build tree. No target removes a toolchain.

### Checks and git hooks

The checks are not ours. [pre-commit](https://pre-commit.com) runs them, and `.pre-commit-config.yaml` is the one place that says which upstream tool checks what, each pinned to a revision that `pre-commit autoupdate` bumps in a reviewed diff: clang-format for C++, biome for TypeScript and JSON, ruff for Python, shellcheck and shfmt for shell, whitespace and syntax hooks for the rest, and gitlint for commit messages against the rules in [CLAUDE.md](../CLAUDE.md), with `.gitlint` holding the settings. The clang-format is the one that ships with the LLVM version we pin, so the formatter and the compiler agree.

The hooks are part of the dev environment, so `make deps-dev` provisions both: the tools, from `uv.lock`, and the hooks in this clone. A hook that rewrites a file fails the commit with the fix already applied, so the loop is review, stage, commit again. The hooks see staged files only; `pre-commit run --all-files` is the same set over the whole tree, which is what CI runs.

### The toolchain

llops, alive-tv and llubi are built from source, from the pins in `scripts/depman.sh`, against one LLVM. Mixing builds is unsupported: the LLVM tools agree on what a module means only when they share an LLVM, and a system LLVM or a packaged alive2 is not a configuration any target produces. llrwt is the exception: it is a Lean binary built from VeIR that translates through the toolchain's own mlir-translate and mlir-opt at run time, so what counts as built is the binary answering `--version` and listing its rules.

A toolchain is one directory holding that build, and one can serve several checkouts. Its layout is a contract between `scripts/depman.sh`, which builds into it, and `engine/core/toolchain.ts`, which reads from it:

```
<toolchain>/llvm-project/build/bin/llvm-config
<toolchain>/alive2/build/alive-tv
<toolchain>/llubi-legacy/build/llubi
<toolchain>/veir/.lake/build/bin/llrwt
<toolchain>/llops/build/llops
<toolchain>/toolchain.json      what was built, from which revisions
```

Where that directory is has one answer: the `TOOLCHAIN` environment variable, then `toolchain` in `config.jsonc`, then `deps/` in the repository. `scripts/depman.sh toolchain` prints it, and the Makefile, the agent and `llops/test/llops_test.py` ask rather than resolving it again.

A run reads the toolchain before it proves anything: it asks the LLVM tools which release they carry and stops if they disagree or one is missing, while llrwt answers with its version instead. What it found, with `toolchain.json`, goes into `start`.

### Dependencies

`scripts/depman.sh` owns the toolchain, and the host tools beside it: elan with the Lean llrwt is built with, bun with the JS packages, and uv with the Python ones. The host tools are not part of the toolchain and are installed where their own installers put them; a machine that already has one keeps it. `make install-deps` builds what is missing and then llops. `make deps-status` reports what is there and fails if any dependency is missing. A single dependency is `make deps-llvm`, `make deps-alive2` and so on, and `FORCE=1` rebuilds one that is already present.

What counts as missing is one check per dependency, so a build that already fits is left alone. For LLVM it is an `llvm-config` in the toolchain reporting the pinned release, with RTTI, which alive2 needs. For alive2 and llubi it is the binary being there and reporting that same release. For veir it is llrwt being there and listing its rules. For the Python packages it is `uv sync --check`, which compares the environment against `uv.lock` the way `bun.lock` pins the JS side, and for the dev environment the same plus the git hooks being in place. Prerequisites we do not install (git, cmake, ninja, curl, a C++ compiler, and the Z3 development headers alive2 needs) are reported with the command that installs them. Building veir needs lake, which elan provides, so elan is ensured first.

Six details are worth knowing before changing that script:

- The pins live at the top of it. Moving the LLVM pin means rebuilding alive2, llubi and llops against it.
- LLVM is built with shared libraries, RTTI, assertions and `LLVM_ABI_BREAKING_CHECKS=WITH_ASSERTS`, and with lld where the machine has it. alive2 does not configure without RTTI. `LLVM_TARGETS` and `LLVM_PROJECTS` widen the build, which is X86 and llvm alone by default.
- llubi is the out-of-tree interpreter at dtcxzyw/llvm-ub-aware-interpreter, not the rewrite in `llvm/tools`.
- alive2 builds `alive-tv` only with `-DBUILD_LLVM_UTILS=1`.
- uv provides the Python interpreter as well as the packages, so a machine needs no system Python for `make deps-py`. It is still needed for the stdlib-only scripts, `kernel/check.py` above all, which run under whatever `python3` a consumer has.
- `py` and `dev` share one environment: `py` installs what a run needs, `dev` adds what a contributor needs. Both sync with `--inexact`, so installing either never removes what the other put there.

The LLVM build is the expensive one, roughly an hour and tens of gigabytes. Everything else is minutes, and llops is seconds.

## Testing

- llops: `llops/test/llops_test.py` drives the binary over its JSON protocol, which is the interface under test; see [llops.md](./llops.md).
- Agent: bun test for state, drivers (against stub binaries), and tool semantics; goal tree derivation replayed from recorded trajectories.
- Scripts: standard library unittest, run by `make test-scripts`.
- kernel/check.py: `kernel/check_test.py`, run by `make test-kernel`. Golden packages that must pass and bent ones that must fail; the second half is the one that matters.
- examples: `engine/examples/` holds a pair and the script that settles it, one file per scenario, with the verdict it claims when that is not `verified`. The example list lives there with them, and `engine/core/prove.ts` runs one; `bun test` runs each one against the toolchain in `engine/test/examples.test.ts`, and runs each verified one again against a checker that agrees with everything, which needs no solver and tests only which moves the framework makes. `make examples` runs them into `sessions/`, which is what the visualizer and the certificate checker read.
