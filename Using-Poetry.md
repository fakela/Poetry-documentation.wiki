## Creating a new project

Let’s create a new project using poetry. Poetry has a CLI you can run on your terminal, which allows us to create and configure Python projects easily. To get started copy and paste the following command on your terminal.

```
poetry new poetry-project
```

This generates a standard Python folder structure for our new project named poetry-project very easy. The structure of a project created with Poetry looks like this:
```
/poetry-project
├── README.md
├── poetry_project
│   └── __init__.py
├── pyproject.toml
└── tests
    ├── __init__.py
    └── test_poetry_project.py
```
The most important file here is `pyproject.toml` which holds all the information necessary to manage our package. This is where we define everything from our project's metadata, dependencies, scripts, and more. This is what the `pyproject.toml` looks like

```
[tool.poetry]
name = "poetry-project"
version = "0.1.0"
description = ""
authors = ["Favour Kelvin <youremail@example.com>"]

[tool.poetry.dependencies]
python = "^3.8"

[tool.poetry.dev-dependencies]
pytest = "^5.2"

[build-system]
requires = ["poetry>=1.0.0"]
build-backend = "poetry.masonry.api"
```

Here we have four sections defined:
* The first section defines all metadata not related to dependency packages like name, version, etc..
* The second section defines all the dependencies needed for the project.
* The third section defines all development dependencies not necessary to build the project, but to perfom other actions like testing, building, documentation, etc. Dev dependencies are packages that contributing developers should download to iterate on this project.
* The fourth section defines a build system. This is section is usually not touched unless you upgrade your version of Poetry.

If you don’t like that poetry initializes a project for you or if you already have a project that you want to control with poetry, you can use the init command. You will get an interactive shell to configure your project.

```
cd pre-existing-project
poetry init
```