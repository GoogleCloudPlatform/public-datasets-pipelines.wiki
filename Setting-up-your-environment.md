# Requirements

## General
- Python `>=3.8,<3.10`. We currently use `3.8`. For more info, see the [Cloud Composer version list](https://cloud.google.com/composer/docs/concepts/versioning/composer-versions).
- [Poetry](https://github.com/python-poetry/poetry) for installing and managing dependencies.
- [gcloud](https://cloud.google.com/sdk/gcloud) command-line tool with Google Cloud Platform credentials configured. Instructions can be found [here](https://cloud.google.com/sdk/docs/initializing).

## For building data pipelines
- Familiarity with [Apache Airflow](https://airflow.apache.org/docs/apache-airflow/stable/concepts/index.html) (`>=v2.1.4`)
- [Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli) `>=v0.15.1`
- [Google Cloud Composer](https://cloud.google.com/composer/docs/concepts/overview) environment running [Apache Airflow](https://airflow.apache.org/docs/apache-airflow/stable/concepts.html) `>=2.1.0` and Cloud Composer `>=2.0`. To create a new Cloud Composer environment, see [this guide](https://cloud.google.com/composer/docs/how-to/managing/creating).

# Environment setup

## gcloud
Download and install the `gcloud` CLI tool [here](https://cloud.google.com/sdk/docs/install). Once installed, go through the initial setup via

```bash
gcloud init
```

## Python
We strongly recommend using a Python manager on your machine. If you are a Mac user, one solution is to use [Homebrew](https://brew.sh/) to install [pyenv](https://github.com/pyenv/pyenv). Once you have `pyenv` installed, you can install any python version you like. We currently support the `3.8.12` version of Python. Follow the instructions [here](https://github.com/pyenv/pyenv#set-up-your-shell-environment-for-pyenv) once you install pyenv to properly set up your shell environment.

## Dependency management using Poetry 
We use [Poetry](https://github.com/python-poetry/poetry) to make environment dependencies more deterministic and uniform across different machines.

If you haven't done so, install Poetry using these [instructions](https://python-poetry.org/docs/master/#installation). We recommend using poetry's official installer:

```bash
# Note: We're currently using their preview branch for features not yet found in their official release.
curl -sSL https://install.python-poetry.org | python3 - --preview
```

Once Poetry is installed, you may create a new virtual environment for it:
```bash
poetry init
```

You can activate the new virtual environment, if it is not already activated:
```bash
poetry shell
```

### Installing dependencies
Dependencies are specified in `pyproject.toml` and can be installed based on the dependency group you intend to use: `pipelines` or `docs`.

#### Installing dependencies for pipeline development
If you intend to develop data pipelines, install the dependencies as follows:

```bash
poetry install --only pipelines
```

#### Installing dependencies for doc set development
If you intend to contribute to the datasets' documentation set (a.k.a. doc set), install the dependencies as follows:
```bash
poetry install --only docs
```

## Additional setup

### Pipeline development: Set up Airflow and run unit tests
After the dependencies are installed, initialize the Airflow database:

```bash
poetry run airflow db init
```

Finally, to ensure you have a proper setup for pipeline development, run the tests:
```
poetry run python -m pytest -v tests
```
### Doc set development: Set up authentication for Colab
The default development environment for the documentation set is [Colab](https://colab.sandbox.google.com/). If you choose to develop doc set content using your local machine, you'll need to authenticate yourself using `gcloud`:

```bash
gcloud auth login
```