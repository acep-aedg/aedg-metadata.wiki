## Prior work

There were 2 experiments before I started this repo. 

1. aedg-metadata-sandbox: A collection of Jupyter Notebooks where I played with the [Frictionless Framework](https://framework.frictionlessdata.io) and OEMetadata. There is also a collection of examples of schemas and some attempts to built metadata by hand.
2. An aborted attempt to use [scientific-python/cookie](https://github.com/scientific-python/cookie) to build this repo using all the best practices of modern Python programming. I had to abort because adding everything all at once made it impossible to debug the failures of `pre-commit`, `pylint`, and `Mypy`.

## Starting with `uv`

Instead of installing everything all at once, I started with a basic `uv` virtual environment and built on from there.

### `uv` initialization

``` shell
% uv init --package aedg-metadata
% cd aedg-metadata
% uv env
% source .venv/bin/activate
% uv add typer
```

## CLI configuration

Typer is what I chose to use to configure the command line interface (CLI). I had tried `click` before, but I do not need all the configuration options. I need simplicity. To configure the CLI, I added"

1. `cli.py` with a silly greeting function from an example version of "Hello World"
2. `__main__.py` to install the greeting as the main function in the module

Then I added this bit to `pyproject.toml` to create the entry point 

```
[project.scripts]
aedg_metadata = "aedg_metadata.cli:app"
```

Then install the whole thing and test it out

``` shell
% uv sync
% aedg_metadata Liz --count 5
(aedg-metadata) (base) eldobbins@FBK-HP0WWHD aedg-metadata % aedg_metadata Liz --count 5
Hello Liz!
Hello Liz!
Hello Liz!
Hello Liz!
Hello Liz!
```

## Adding previously developed OEMetadata-based code

Copied in a file called `get_meta.py` that builds the metadata JSON from the OEMetadata template. Copied in the "registry" files I had already been playing with - YAML list of licenses, fields, and agents. Then add the packages my code depends upon.

``` shell
% uv add oemetadata
% uv add pyyaml
% uv add jsonschema
```

At this point, I can run the code and `diff` it with a version I previously created in the sandbox. (The CLI isn't hooked up right yet)

``` shell
% cd src/aedg_metadata
% python ./gen_meta.py
```

## Add to a GitHub repo

`uv init` makes it a git repo, so I have been tracking changes all along.  Now that it seems to be working OK, I'm ready to make a new repo on GitHub and link it to my local repo.  These commands were suggested by GitHub:

``` shell
% git remote add origin git@github.com:acep-aedg/aedg-metadata.git
% git branch -M main
% git push -u origin main
```




 
