## Getting Started

* [Installing Poetry on Windows](#installing-poetry-on-windows)
* [Installing Poetry on OSX/Unix](#installing-poertry-on-osx/linux)




To get started with installing poetry I assume we have python 3 installed. Having the right version of python makes it easy to install Poetry.

## Installing Poetry on Windows

To install Poetry on Windows, open a PowerShell window and then copy this:

```
(Invoke-WebRequest -Uri https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py -UseBasicParsing).Content | python -
```
Then make sure `%USERPROFILE%\.poetry\bin` is your PATH variable. You can edit this by searching your Start menu for `environment` and edit the environment variables for your account.

## Installing Poetry on OSX/Unix

To install Poetry on Linux and Mac etc, copy and paste the following command on your terminal.

```
curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python
``

Then make sure $HOME/.poetry/bin is in your PATH variable. Most likely, Poetry has already modified your ~/.profile to source $HOME/.poetry/env, but you can double-check this or configure the PATH in the way you choose.
