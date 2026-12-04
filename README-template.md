![The AI Alliance banner](https://the-ai-alliance.github.io/assets/images/ai-alliance-logo-horiz-pos-blue-cmyk-trans.png)

# README for MICROSITE_TITLE_MACRO

> [Published website](https://the-ai-alliance.github.io/REPO_NAME_MACRO/)

This repo contains the code and documentation for the AI Alliance MICROSITE_TITLE_MACRO. See the [published website](https://the-ai-alliance.github.io/REPO_NAME_MACRO/) for project details.

The rest of this README provides information for contributors, developers, and users of this repository.

## Getting Involved

We welcome contributions as PRs. Please see our [Alliance community repo](https://github.com/The-AI-Alliance/community/) for general information about contributing to any of our projects. This section provides some specific details you need to know.

In particular, see the AI Alliance [CONTRIBUTING](https://github.com/The-AI-Alliance/community/blob/main/CONTRIBUTING.md) instructions. You will need to agree with the AI Alliance [Code of Conduct](https://github.com/The-AI-Alliance/community/blob/main/CODE_OF_CONDUCT.md).

All _code_ contributions are licensed under the [Apache 2.0 LICENSE](https://github.com/The-AI-Alliance/community/blob/main/LICENSE.Apache-2.0) (which is also in this repo, [LICENSES/LICENSE.Apache-2.0](LICENSES/LICENSE.Apache-2.0)).

All _documentation_ contributions are licensed under the [Creative Commons Attribution 4.0 International](https://github.com/The-AI-Alliance/community/blob/main/LICENSE.CC-BY-4.0) (which is also in this repo, [LICENSES/LICENSE.CC-BY-4.0](LICENSES/LICENSE.CC-BY-4.0)).

All _data_ contributions are licensed under the [Community Data License Agreement - Permissive - Version 2.0](https://github.com/The-AI-Alliance/community/blob/main/LICENSE.CDLA-2.0) (which is also in this repo, [LICENSES/LICENSE.CDLA-2.0](LICENSES/LICENSE.CDLA-2.0)).

### We use the "Developer Certificate of Origin" (DCO).

> [!WARNING]
> Before you make any git commits with changes, understand what's required for DCO.

See the Alliance contributing guide [section on DCO](https://github.com/The-AI-Alliance/community/blob/main/CONTRIBUTING.md#developer-certificate-of-origin) for details. In practical terms, supporting this requirement means you must use the `-s` flag with your `git commit` commands.

## About the GitHub Pages Website Published from this Repo

The website is published using [GitHub Pages](https://pages.github.com/), where the pages are written in Markdown and served using [Jekyll](https://github.com/jekyll/jekyll). We use the [Just the Docs](https://just-the-docs.github.io/just-the-docs/) Jekyll theme.

See [GITHUB_PAGES.md](GITHUB_PAGES.md) for more information.

### Quick Tip - View the Website Locally

See [GITHUB_PAGES.md](GITHUB_PAGES.md) for information on viewing the site locally with `jekyll`.

> [!NOTE]
> As described above, all documentation is licensed under Creative Commons Attribution 4.0 International. See [LICENSES/LICENSE.CC-BY-4.0](LICENSES/LICENSE.CC-BY-4.0).

<a id="development-anchor"></a>

## Setting Up for Development

> [!NOTE]
> This section applies only to projects with source code, especially Python. For projects that are just website content, this section doesn't apply. However, if you want to create a GitHub repo release for website versions, using tools provided in the `tools` directory, see [Creating a New GitHub Repo Release](#creating-a-new-github-repo-release).

This project uses [`uv`](https://docs.astral.sh/uv/) for Python package management and [GNU `make`](https://www.gnu.org/software/make/) for running commands. GNU `make` is included with Linux and MacOS distributions. If you are on Windows, try using [Make for Windows](https://gnuwin32.sourceforge.net/packages/make.htm).

If you can't use GNU `make`, you can run the underlying `uv` commands directly, as discussed below.

If you can run GNU `make`, run the following command:

```shell
make one-time-setup
```

This command will install [`uv`](https://docs.astral.sh/uv/) and [`fswatch`](https://emcrisostomo.github.io/fswatch/) (discussed [below](#development-tasks)), if they aren't already installed _and_ you have [HomeBrew](https://brew.sh/) installed. Then the target will install the project's Python library dependencies.

If the command worked successfully, you can skip to [**Development Tasks**](#development-tasks). Otherwise, install `uv`, `fswatch`, and the Python dependencies as follows.

### Install `uv`

If you don't have `uv` installed already and you don't have [HomeBrew](https://brew.sh/) installed, run one of the following commands:

**Linux/MacOS:**

```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows:**

```shell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Install `fswatch`

Install the cross-platform `fswatch` as described on its [website](https://emcrisostomo.github.io/fswatch/).

### Install the Python Dependencies

After `uv` is installed, run these commands to complete the setup of your Python environment:

```shell
uv venv                     # Create the virtual environment
source .venv/bin/activate   # Activate the environment: MacOS and Linux
# .venv\Scripts\activate    # Activate the environment: Windows
uv pip install -e ".[dev]"  # Install all dependencies
```

## Development Tasks

This section discusses the common code _quality_ checks automated using `make` targets, along with the `uv` commands invoked. An "umbrella" target `before-pr` invokes all of them as a gate for pull requests (see [Before You Submit a PR](#before-you-submit-a-pr)).

We will show both the GNU `make` command for a task, followed by the corresponding `uv` commands that are invoked as part of building the `make` target. Note that most of the `make` targets also do some other steps, like checking if required tools and directories exist. We recommend using the `make` commands if at all possible.

> [!TIP]
> 1. Use `make -n some_target` to see the command invocations used when `some_target` is built, without executing those commands.
> 2. _All_ the `make` targets have a `*-watch` variant, which will keep invoking the commands as files are saved. However, when a command has its own built-in watch feature, like `ruff` and `ty` (discussed below), that feature is used. Otherwise, for all other `make` targets (for example, `unit-tests`), the CLI command [`fswatch`](https://emcrisostomo.github.io/fswatch/), which we installed above, is used in an "infinite" loop to watch the file system and invoke the make target when changes are detected. `fswatch` supports almost all platforms, including Windows.

### Running Tests

We use [pytest](https://docs.pytest.org/) for testing. Using `make`:

```shell
make unit-tests   # "tests" is also defined as an alias for "unit-tests".
```

This runs `pytest` with coverage reporting, using the following commands:

```shell
cd src
uv run coverage run -m pytest -v -s .
uv run coverage report -m
```

### Code Formatting

Use _one_ of the following commands to format the Python code with `black`:

```shell
make format # makes the "black" target
make black
```

This runs `black` to format your code. Here are the equivalent commands (assuming you start back at the repo root directory, the parent of `src`):

```shell
cd src
uv run black .
```

> [!NOTE]
> Since `black` may modify your code, make sure you commit any changes made. When `black` is invoked as part of the PR `before-pr` target, a flag is used to check if this target is being built by the PR process itself or just locally on your machine. When used in the actual PR process, `black` won't modify the code. Instead, it will fail if it _wants_ to modify your code.

### Linting

Use _one_ of the following commands to lint the Python code with `ruff` and `pylint`:

```shell
make lint # makes the "ruff" and "pylint" targets
make ruff pylint
```

Or use these commands:

```shell
cd src
uv run ruff check --fix  .
uv run pylint --recursive=y --ignore=.venv --ignore-patterns='.*cache.*'  .
```

There is also a `--watch` CLI option for `ruff` that keeps it running as you fix mistakes and save the files. We have a custom `make` target for this purpose. Use _one_ of the following command choices:

```shell
make ruff-watch
# Or use the following:
cd src
uv run ruff check --watch .
```

### Type Checking

Use _one_ of the following commands to type check the Python code with `ty`:

```shell
make type-check # makes the "ty" target
make ty
```

Or use these commands:

```shell
cd src
uv run ty .
```

Like `ruff`, `ty` also has a `--watch` CLI option that keeps `ty` running as you fix mistakes and save the files. We have a custom `make` target for this purpose. Use _one_ of the following command choices:

```shell
make type-check-watch
# Or use the following:
cd src
uv run ty --watch .
```

### Creating a New GitHub Repo Release

To create a new release in the GitHub repo run _one_ of the following three commands:

```shell
make release
tools/create-release.sh
tools/create-release.sh M1 V0.2.0  # example: milestone then version strings
```

The `make release` command runs `tools/create-release.sh`, which will prompt you for the milestone and version strings, or you can specify them explicitly, as in the third example.

The following flags are useful:

```shell
tools/create-release.sh --help             # show help on the command
tools/create-release.sh --check M1 V0.2.0  # validate the milestone and version strings only.
```

The `--check` option just validates the milestone and version strings, then exits. You can also let the script prompt you for them, if you don't provide them. If one or both strings has an invalid format, an error message is returned and a nonzero exit code is returned. If they are valid, a message is printed and a zero exit code is returned.

The required formats are as follows:

* Milestone: `Mn`, where `n` is a non-negative integer.
* Version: `Vi.j.k`, where `i`, `j`, and `k` are non-negative integers.

> [!NOTE]
> Our informal convention for the version string is `V0.n+1.k`, i.e., for `M1`, all versions will be `V0.2.k`. However, the script doesn't enforce this convention, as we may eventually change it.

