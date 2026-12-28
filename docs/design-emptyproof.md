# Design: emptyproof as an optional dependency

Status: for review. Nothing here is built yet. The ones marked **to review** are proposals.

## Decided

- **Optional, not required,** for now (the maintainer, 2026-12-28). The core stays the Python standard library only. emptyproof becomes required once its public API reaches 1.0.
- **emptyproof knows mutant_strain fully:** its runs, `--threshold` as the gate and `--since` ([emptyproof#981](https://github.com/found-empty/emptyproof/issues/981)), and its ignored mutants, exclusions and relaxed safety nets as silences ([emptyproof#974](https://github.com/found-empty/emptyproof/issues/974)).

## Why

mutant_strain knows exactly what each test's program is built from, but it doesn't know what kind of code a file is. It names vendored code only by its folder (`third_party`, `extern`, a googletest copy) and only warns about it. It has no idea of generated code, so it mutates generator output, which no test of the project's own can usefully kill. emptyproof decides each file's role for every check it runs: product, test, example, tooling, vendored (by folder, submodule or its configuration) and generated. One answer for the whole family is better than two lists that drift apart.

## What it adds

With emptyproof installed, mutant_strain takes three things from emptyproof's public API ([emptyproof#975](https://github.com/found-empty/emptyproof/issues/975)), and nothing else:

1. **Vendored code.** It replaces `vendored.py`'s folder names. The warning stays a warning: mutants in vendored code are still run unless `exclude` says otherwise. The warning names why the code is vendored ("a git submodule", "`third_party/`", "named in `.emptyproof.toml`").
2. **Generated code** (**to review**). A file that an external generator wrote (protobuf, flex and bison output) isn't mutated, and the run says so, once for each folder. A file an in-repository generator writes is the project's own product, as emptyproof judges it, so it's mutated. Proposal: skip external generator output by default, with `mutate_generated = true` in `mutant_strain.toml` to mutate it anyway.
3. **Whether CI's run gates** (**to review**). From emptyproof's mutation-testing answer, a note at the end of a run, never a failure: "CI runs mutant_strain without `--threshold`, so a survivor fails nothing", or "CI runs it on every change, not only on what changed (`--since`)". Proposal: on by default, `--no-ci-note` to turn it off.

What stays mutant_strain's own:

- **Test code.** The build says which sources each test's program is made of, which is more exact than any name. `not_test_code` still names the exceptions.
- **The safety nets.** They read the configured build folder (`CMakeCache.txt`), which shows the flags really used, where emptyproof reads the build files.

mutant_strain.toml's `exclude`, `not_vendored` and `not_test_code` keep the last word over what emptyproof says.

## How

- **The extra:** `pip install "mutant_strain[emptyproof]"`, giving `emptyproof>=0.1,<0.2; python_version >= "3.12"`. emptyproof needs Python 3.12; mutant_strain's core stays at 3.11. emptyproof pulls in PyYAML and pathspec, neither of which has dependencies of its own.
- **One module imports it:** `mutant_strain/project_roles.py`. It asks for emptyproof with `importlib.util.find_spec`, and returns roles from emptyproof or from `vendored.py`'s folder names. Nothing else in mutant_strain imports emptyproof, so the core runs and is tested without it.
- **One analysis per commit.** emptyproof's analysis takes about a second on a small project, more on a large one. mutant_strain needs a clean working tree, so the result is cached in the build cache by commit, and a rerun at the same commit doesn't analyse again.
- **Unknowns are said, never dropped.** If emptyproof can't read part of the project, the roles it can't settle fall back to the folder names, and the run says which ("roles of `src/gen/` not known to emptyproof: folder names used"). An emptyproof error falls back the same way, with one line saying so; it never stops a run.
- **The run says which it used:** the first lines name "roles: emptyproof 0.1.x" or "roles: folder names", so a report tells you which answer it rests on.
- **`--roles names`** forces the folder names, even with emptyproof installed, for a run that must not depend on it.

## Testing

- **CI runs the suite twice:** without the extra (Python 3.11, the core's floor) and with it (Python 3.12).
- **Unit tests use a fake** of the two emptyproof calls, so the fallback paths, unknown roles and errors are each tested without emptyproof installed.
- **A contract test** with the real extra runs `project_roles` on `tests/fixtures/sample_project`, with a vendored folder and a generated file added, and checks the roles it gets. A change in emptyproof's API then shows here first.
- **emptyproof runs on mutant_strain's CI** already. With #981 in, its mutation-testing check judges mutant_strain's own use of itself.

## Depends on

- [emptyproof#975](https://github.com/found-empty/emptyproof/issues/975): the public API, with a code-roles view that includes generated code, and a mutation-testing answer.
- [emptyproof#981](https://github.com/found-empty/emptyproof/issues/981): emptyproof knowing mutant_strain's runs, for item 3.
- emptyproof on PyPI, or both installed from git until then.

## Not decided yet

- Whether generated code is skipped or only warned about by default (item 2).
- Whether the CI note is on by default (item 3).
- Whether `mutant_strain.toml` and emptyproof's configuration should share one list of named code, so a project names its vendored or generated folders once.
