<h1 align="center">PyRepro</h1>

<p align="center"><strong>Turn a failing Python repository into a smaller, verified reproducer.</strong></p>

<p align="center">
  <a href="https://github.com/bitxige/PyRepro/actions/workflows/ci.yml"><img alt="GitHub Actions CI" src="https://github.com/bitxige/PyRepro/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="pyproject.toml"><img alt="Python 3.10 or later" src="https://img.shields.io/badge/Python-3.10%2B-315b87"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/License-MIT-315b87"></a>
</p>

<p align="center">
  <img src="docs/assets/pyrepro-banner.webp" alt="Illustration of a large dependency graph reduced to a small graph while preserving the amber failure path" width="880">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#see-it-run">Demo</a> ·
  <a href="#repository-results">Results</a> ·
  <a href="docs/user-guide.md">User guide</a>
</p>

Sharing a bug in a large Python project often means manually removing code
and rerunning the failing command. Give PyRepro the project directory and the
command that triggers the failure. It tries removing files and code in a disposable copy,
reruns your command, and keeps a change only if the target failure still
occurs. The smaller project is ready to hand off with the same reproduction
command.

> **Static analysis guides reduction. Execution validates it.**

## Quick start

**Requires Python 3.10 or newer.** For this example, use Linux, WSL, or Windows
and a shell with the active Python environment on its path.

```bash
git clone https://github.com/bitxige/PyRepro.git
cd PyRepro
python -m pip install .
```

Run the bundled, dependency-free method-reduction example from the checkout.
For PowerShell, put the command on one line and omit the trailing backslashes.

```bash
python -m pyrepro reduce benchmarks/synthetic/case_method/input \
  --mode fast --max-oracle-executions 32 \
  --pytest-node benchmarks/regression_test.py::test_method_failure \
  --output ./reduced-example --html-report ./reduction.html \
  -- python benchmarks/adapter.py
```

The fixture shrinks from **45 to 36 Python lines**, with the same failure in
**all three final checks**. Open `reduction.html` to see the result. To run it
again, choose a new output directory. For your own project, put the command
that already reproduces your issue after `--`, and choose an output directory
outside that project. The [user guide](docs/user-guide.md) covers target
environments and the available failure conditions.

## See it run

<p align="center">
  <img src="docs/assets/pyrepro-quick-start.gif" alt="Recorded terminal run of the PyRepro quick start, showing a successful 3 out of 3 final verification" width="880">
</p>

The terminal recording uses the included
[method-reduction fixture](benchmarks/synthetic/case_method/README.md).
The application command intentionally raises a `ValueError`; PyRepro keeps
that failure while removing unrelated methods.

## How it works

1. **Establish the failure.** Run the supplied command three times to check that
   the starting behavior is stable. Match an exception (the default), a
   specific exit code, or a literal or regex marker in command output.
2. **Try smaller candidates.** Search across imports, files and file groups, and
   supported definitions, methods, statements and data entries. Each candidate
   is run in a disposable copy. An edit only survives when the configured
   failure consistency validator confirms a match.
3. **Verify and publish.** Target-aware runs check the result three more times
   in a staging directory before publishing it without overwriting an existing
   destination. They also verify that the source tree has not changed.

| Mode | Pick it when | How it stops |
| --- | --- | --- |
| **Fast** | You want a verified result within a set budget. | Requires a target pytest node and an execution limit. It reserves three executions for final verification. |
| **Standard with a target node** | You can spend more time searching for a smaller result. | By default it repeats the same reducer pipeline until a full pass accepts no edits. |

The CLI calls the failure consistency validator an `oracle`. See the
[configuration examples](docs/user-guide.md)
for exact exception matching, exit codes, and output markers. The report
options support HTML for review, JSON for automation, and JSONL for per-probe
records. The [report schema](docs/report-schema.md) describes their fields.

> [!IMPORTANT]
> Use PyRepro with trusted local projects and commands. It executes the command
> you supply in a disposable copy, which does not sandbox that command.
> Prepare the target project's environment and dependencies before running.

## Repository results

Two archived repository-scale trials used controlled failures in upstream
Python projects. Fast and Standard each started from the same input for the
given project. Every result below passed all three final checks.

| Project | Original Python lines | Fast | Standard | Standard reduction |
| --- | ---: | ---: | ---: | ---: |
| Rich | 38,480 | 8,092 | 4,659 | **87.89%** |
| Tactics2D | 66,892 | 5,355 | 3,539 | **94.71%** |

These are measured results for those inputs and configurations. Standard
finishes relative to the enabled reducers, so its output has no guarantee of
global minimality. See the [repository evaluation](docs/evaluation/competitor-repository-applicability.md#project-level-pyrepro-evidence)
and the [Tactics2D input and fault setup](benchmarks/tactics2d_intersection/README.md).

## Platform support

Target-aware Fast and Standard publish atomically without overwriting the
destination on Linux, WSL, and Windows. These modes require a supported
publication backend. On macOS, the CLI rejects them before starting a
reproduction command. See the [platform and workflow details](docs/user-guide.md#8-platform-support).

## Documentation and contributing

- [Architecture](docs/architecture.md) for the reducers, execution and publication.
- [Requirements](docs/requirements/) and [evaluation](docs/evaluation/) for accepted behaviors and benchmark evidence.
- [Contributing](CONTRIBUTING.md) and [changelog](CHANGELOG.md) for development setup and project changes.

PyRepro is available under the [MIT license](LICENSE).
