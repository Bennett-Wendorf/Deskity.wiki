# Correct Python Version not Installed
If you don't have the correct version of Python installed to run the application, the `pipenv install` command will warn you about this and fail to properly execute. If you already have `pyenv` installed, it will prompt you to install the correct version of Python.

If you don't already have `pyenv` installed, `pipenv` will warn you that it cannot find `pyenv` to install the correct python version. In this case, you can install `pyenv` from your package manager, and rerun the `pipenv install` command.

`Pyenv` may require you to modify your `.bashrc` to work properly. You can find instructions on how to do this by running `man pyenv`.