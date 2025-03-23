Forgive the hastiness with which this is sketched out. It seems to be changing all the time, and these notes are liable to become outdated very soon

## Groups

In `pyproject.toml`, this looks like:

``` yaml
[dependency-groups]
dev = [
    "myst-parser>=4.0.1",
    "pydata-sphinx-theme>=0.16.1",
    "pytest>=8.3.5",
    "sphinx>=8.2.3",
    "sphinx-autoapi>=3.6.0",
]
```

### uv

`uv` has a concept called [Dependency Groups](https://docs.astral.sh/uv/concepts/projects/dependencies/#dependency-groups) which you can use to define dependencies that are installed locally and not included in the published package. There is a standard one called `dev` which can be used for development tools like `pytest` and `sphinx` document generation.

commands:

``` shell
% uv add --dev purest
% uv sync  # dev is synced by default
% uv sync --no-dev  # to no install dev stuff
```

### pip

After `uv` made this up, `pip` developers implemented the ability to install these groups using `pip` v25.1.dev0.  When I was working on this, this was not yet in the stable version of `pip` yet. Because it wasn't stable, I chose to use optional dependencies, but here are `pip` docs for [Dependency Groups](https://pip.pypa.io/en/latest/user_guide/#dependency-groups) if they are desired in the future.

commands

``` shell
% python -m pip install --group dev
```

## Optional dependencies

In `pyproject.toml`, this looks like:

``` yaml
[project.optional-dependencies]
docs = [
    "myst-parser>=4.0.1",
    "pydata-sphinx-theme>=0.16.1",
    "sphinx>=8.2.3",
    "sphinx-autoapi>=3.6.0",
]
test = ["pytest>=8.3.5"]
```

### uv

These are defined as optional features of a package - so almost extensions. They are called "extras" and are not synced by default.

commands:

``` shell
% uv add pytest --optional test
% uv sync --extra test
% uv sync --all-extras
```

### pip

These are requested as `package[extras]`. On a Mac, the square brackets are interpreted by zsh in its own way so they need special treatment. When you are in the same directory as `pyproject.toml`, "package" becomes ".".

commands

``` shell
% pip install '.[test]'
or
% pip install .\[test\]