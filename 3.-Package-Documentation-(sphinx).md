I am using `sphinx` to create documentation published at [acep-aedg.github.io/aedg-metadata/](https://acep-aedg.github.io/aedg-metadata/). This based on work already done by Jesse at https://acep-uaf.github.io/pce-database/index.html; I tried following the instructions at Scientific Pythons [Writing Documentation](https://learn.scientific-python.org/development/guides/docs/) but I kept running into troubles with the GitHub Actions so I gave up and copied what he did.

## Try 1

The initial set-up looked like

```
aedg-metadata/
├── docs/
│   ├── conf.py
│   ├── index.md  # Containing a simple "Hello World" statement
(...)
```

[Sphinx](https://www.sphinx-doc.org/en/master/) was installed and executed with: 

``` shell
% uv add --dev sphinx myst-parser  ## Note: later revised pyproject.toml. See wiki page on uv/pip
% sphinx-build docs/ docs/_build
```

This worked locally, and I was able to use a web browser to display the files in `_build/`. However, Scientific Python assumes usage of ReadTheDocs and I wanted to stick with our GitHub pages, so I used the workflow suggested by [Sphinx's Getting Started](https://www.sphinx-doc.org/en/master/tutorial/deploying.html#id1) that used `ammaraskar/sphinx-action@master`. It did not work - errors about not being able to write a log file. Debugging hints suggested using a Makefile instead.

## Try 2

Jesse used a Makefile to trigger `sphinx-build` with `make html` so that was an obvious model to use. The directory structure of docs changed to accommodate a `source/` subdirectory.  New packages were also installed

``` shell
% uv add --dev sphinx-autoapi  ## Note: later revised pyproject.toml. See wiki page on uv/pip
% uv add --dev pydata-sphinx-theme  ## Note: later revised pyproject.toml. See wiki page on uv/pip
```

There are additionally these adjustments for my code

- Add `-a` to the `sphinx-build` in `Makefile` to force processing all files every time because GitHub was not recognizing changes to files
- The GitHub workflow uses `pip install -r docs/requirements.txt` instead of listing packages individually
- `typer` as added to `requirements.txt` because `autoapi` was gagging on `@app`
- Add the generated files (`docs/source/api/aedg_metadata`) to `.gitignore` because GitHub was still using old code
- Pin the version of `astroid` because Google suggested that alpha code could also cause new code to be ignored

Interregnum: completely rewrite `gen_meta.py` - implementing CLI to avoid global variables that were causing problems.