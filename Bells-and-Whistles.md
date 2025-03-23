## Pytest

I will be using `pytest` for unit testing, following the suggestions in the Scientific Python Guide's [Testing tutorial](https://learn.scientific-python.org/development/tutorials/test/). The section I added to `pyproject.toml` called `[tool.pytest.ini_options]` came from that guide.  To install testing:

``` shell
% uv add --dev pytest  ## Note: later revised pyproject.toml. See wiki page on uv/pip
% mkdir tests
```

To `tests/`, I added `test_cli.py` with some example code I picked up from the `typer` documentation's [Testing Tutorial](https://typer.tiangolo.com/tutorial/testing/). To invoke the test, just type `pytest` in the `aedg-metadata/` - it finds all the tests automatically.

## Nox

[Nox](https://nox.thea.codes/en/stable/usage.html) is:

> a command-line tool that automates testing in multiple Python environments, similar to [tox](https://tox.readthedocs.org/). Unlike tox, Nox uses a standard Python file for configuration.

To configure it, I made `noxfile.py` with a session for `pytest`. I got the format of the session from Scientific Python Guide's [Task Runners](https://learn.scientific-python.org/development/guides/tasks/#nox)

``` python
@nox.session
def tests(session: nox.Session) -> None:
    """
    Run the unit and regular tests.
    """
    session.install(".[test]")
    session.run("pytest", *session.posargs, external=True)
```

`external=True` was added because of a warning `nox` gave regarding the way the virtual environment was set-up with `pytest` in it rather than being installed when the `nox` session is initialized.  I also did not install `nox`, but instead ran it via `uv` with:

``` shell
% uvx nox
```

## Ruff for Syntax Checking and Formatting

At Axiom, we used [black](https://black.readthedocs.io/en/stable/the_black_code_style/index.html). It is opinionated, meaning that you cannot configure it. Easier configuration was appealing, but I tried it and didn't like how `black` split the long lines of dictionary keys in `get_meta.py`. So I switched to [Ruff](https://docs.astral.sh/ruff/formatter/).

I set it up according to Scientific Python's suggestions for [Style and static checks](https://learn.scientific-python.org/development/guides/style/) with a long configuration section in `pyproject.toml` called `[tool.ruff.lint]`.


## pre-commit

This is another tool we used at Axiom and described in [Style and static checks](https://learn.scientific-python.org/development/guides/style/). Because I'm familiar with it, I went ahead and installed it using Brew. And I used the basic `.pre-commit-config.yaml` from the Guide.

``` shell
% brew install pre-commit
% pre-commit install
... installed at .git/hooks/pre-commit
```

It can be invoked on the command line with `pre-commit run --all-files`. 

There is also a session in `noxfile.py` so it will run via `nox` as well:

``` python
@nox.session
def lint(session: nox.Session) -> None:
    """
    Run the linter.
    """
    session.install("pre-commit")
    session.run(
        "pre-commit", "run", "--all-files", "--show-diff-on-failure", *session.posargs
    )
```

And, of course, `git commit` triggers the checks. If that changes code, you have to `git add` and `git commit` again.

## Mypy, the ultimate pestilence

[Mypy](https://mypy.readthedocs.io/en/stable/index.html) is a static type checker for Python. With it, you are forced to declare the types of function arguments and returned values. That is sensible, but it spreads its greedy paws into imported modules and decorators also. This is what killed my [scientific-python/cookie](https://github.com/scientific-python/cookie) experiment, but by adding it highlighted what the problem was. 

Two libraries in particular - PyYaml and jsonschema - were throwing errors and while the errors suggesting installing libraries to correct them, installing them with `uv` didn't do anything. I found the reason in the REAMDE at https://github.com/pre-commit/mirrors-mypy, which says:

> `pre-commit` runs `mypy` from an isolated virtualenv so it won't have access to those ... using the --install-types is problematic. Mutating the pre-commit environment at runtime breaks cache and will break parallel builds.

I don't understand much of that, but implies that I cannot install things that will make the errors go away when I'm using `pre-commit` so I chose to quiet the errors instead.

First, I ran it at the command line and found that I could avoid most errors by running it like

``` shell
% uvx mypy --disable-error-code=import-untyped --disable-error-code=import-not-found
```

Then I discovered that `mypy` can be configure via `pyproject.toml` instead of `mypy.ini`, so I added 

```
disable_error_code = ["import-not-found"]
...
[[tool.mypy.overrides]]
module = [ "yaml.*", "jsonschema.*", ]
ignore_missing_imports = true
```

With that addition, `uvx mypy` now runs without errors.  To translate this config to `pre-commit`, `.pre-commit-config.yaml` now includes:

``` yaml
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: "v1.15.0"
    hooks:
      - id: mypy
        files: src|tests
        args: ["--disable-error-code=import-untyped", "--disable-error-code=import-not-found"]
``` 

One final error triggered by the `typer` decorator in `cli.py` was disabled using `# type: ignore[misc]`.

Of course, the documentation warns against ignoring all these errors. If this were more important code, I might worry about that. As it is, things are getting committed so I'm happy.


## Results

Running `nox`:

``` shell
(aedg-metadata) (base) eldobbins@FBK-HP0WWHD aedg-metadata % uvx nox
nox > Running session lint
nox > Creating virtual environment (uv) using python in .nox/lint
nox > uv pip install pre-commit
nox > pre-commit run --all-files --show-diff-on-failure
[INFO] Installing environment for https://github.com/pre-commit/mirrors-mypy.
[INFO] Once installed this environment will be reused.
[INFO] This may take a few minutes...
check for added large files..............................................Passed
check for case conflicts.................................................Passed
check for merge conflicts................................................Passed
check for broken symlinks............................(no files to check)Skipped
check yaml...............................................................Passed
debug statements (python)................................................Passed
fix end of files.........................................................Passed
mixed line ending........................................................Passed
python tests naming......................................................Passed
fix requirements.txt.................................(no files to check)Skipped
trim trailing whitespace.................................................Passed
ruff.....................................................................Passed
mypy.....................................................................Passed
nox > Session lint was successful.
nox > Running session tests
nox > Creating virtual environment (uv) using python in .nox/tests
nox > uv pip install '.[test]'
nox > pytest 
============================================================================================= test session starts =============================================================================================
platform darwin -- Python 3.12.1, pytest-8.3.5, pluggy-1.5.0
rootdir: /Users/eldobbins/Desktop/code/aedg-metadata
configfile: pyproject.toml
testpaths: tests
collected 2 items                                                                                                                                                                                             

tests/test_cli.py ..                                                                                                                                                                                    [100%]

============================================================================================== 2 passed in 0.13s ==============================================================================================
nox > Session tests was successful.
nox > Ran multiple sessions:
nox > * lint: success
nox > * tests: success
```