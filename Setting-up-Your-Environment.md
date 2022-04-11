# Requirements

## General
- Python `>=3.8,<3.10`. We currently use `3.8`. For more info, see the [Cloud Composer version list](https://cloud.google.com/composer/docs/concepts/versioning/composer-versions).
- [Poetry](https://github.com/python-poetry/poetry) for installing and managing dependencies.
- [gcloud](https://cloud.google.com/sdk/gcloud) command-line tool with Google Cloud Platform credentials configured. Instructions can be found [here](https://cloud.google.com/sdk/docs/initializing).

## Pipeline Development
- Familiarity with [Apache Airflow](https://airflow.apache.org/docs/apache-airflow/stable/concepts/index.html) (`>=v2.1.4`)
- [Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli) `>=v0.15.1`
- [Google Cloud Composer](https://cloud.google.com/composer/docs/concepts/overview) environment running [Apache Airflow](https://airflow.apache.org/docs/apache-airflow/stable/concepts.html) `>=2.1.0` and Cloud Composer `>=2.0`. To create a new Cloud Composer environment, see [this guide](https://cloud.google.com/composer/docs/how-to/managing/creating).

# Environment Setup

# gcloud
### Installation
You may download and install the `gcloud` CLI tool [here](https://cloud.google.com/sdk/docs/install). 

### Initialization
Once `gcloud` is installed, you may initialize it using:

```bash
gcloud init
```

## Poetry 
We use [Poetry](https://github.com/python-poetry/poetry) to make environment setup more deterministic and uniform across different machines. 

### Installation and Updating
If you haven't done so, install Poetry using these [instructions](https://python-poetry.org/docs/master/#installation). We recommend using poetry's official installer. Here is a quick installation set of commands:

```bash
# Install Poetry:
curl -sSL https://install.python-poetry.org | python3 -

# Update Poetry:
poetry self update --preview
```

### Initialization
For a new project, you need to initialize Poetry first by running this command:

```bash
poetry init
```

### Virtual Environments
Poetry nicely works with existing virtual environments if one exists, or it creates a new one otherwise.
If you have an existing virtual environment (e.g. using `pyenv virtualenv`), you may simply activate and use it.

If you don't have another solution for virtual management, or if you prefer to let Poetry manage it for you, you may create a new virtual environment inside your project by running from the root directory of your project:

```bash
poetry shell
```

This will create and/or activate the Poetry virtual environment for you. Once that is activated, you may install the required packages.

### Package Installation
Packages enlisted in `pyproject.toml` can be installed simply by running this command:

```bash
poetry install
```

However, we strongly recommend that you install the packages by the group that you need:
#### Pipeline Development:

```bash
poetry install --only pipelines
```

#### Tutorial Development:

```bash
poetry install --only docs
```

This installs dependencies using the specific versions in the `poetry.lock` file.

## Pipeline Development:
Once you install the packages using Poetry, initialize the Airflow database:

```bash
poetry run airflow db init
```

## Tutorial Development:
The default development environment for tutorials is [Colab](https://colab.sandbox.google.com/). If you choose to develope the tutorial on your local machine, you'll need to authenticate yourself using `gcloud`. Use the following command to authenticate your environment:

```bash
gcloud auth login
```

## Running the Tests
To ensure you have a proper setup, run the tests:
```
poetry run python -m pytest -v tests
```