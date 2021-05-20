## Poetry CLI

Poetry's command-line interface is very simple to use. It has features that enable you to manage various configurations for your packages. With Poetry CLI you can: 

* [Installing & Managing Dependencies](#installing--managing-dependencies)
* [Configuring your packages](#configuring-your-packages)
* [Executing Applications](#executing-applications)
* [Building and Publishing](#building-and-publishing)

## Installing & Managing Dependencies

* **poetry shell**: creates a Python virtual environment that will be associated with your project.
* **poetry install**: Installs the dependencies specified in `pyproject.toml`
* **poetry update**: Update dependencies to newer versions.
* **poetry add [package-name**: Adds a dependency to `pyproject.toml`.
* **poetry remove [package-name]**: Removes a dependency from `pyproject.toml`
* **poetry export -f requirements.txt > requirements.txt**: Exports the contents of your project's `.lock` file to `requirements.txt`.

## Configure your packages
* **poetry config**: shows the paths of the current virtual environment, or environment variables.
* **poetry show**: shows packages currently installed to the project, including dev-dependecies.
* **poetry check**: Checks for errors in `pyproject.toml`.


## Executing Applications
* **poetry run [script-name]**: Executes a script specified in `[tool.poetry.scripts]` section of `pyproject.toml`.


## Building and Publishing
* **poetry build**: Builds a package.
* **poetry publish**: Publishes the output of the build to the project's external repository PyPi.
