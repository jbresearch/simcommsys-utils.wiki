<!--
Copyright (c) 2025 Mark Mizzi

This file is part of SimCommSys.

SimCommSys is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

SimCommSys is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with SimCommSys.  If not, see <http://www.gnu.org/licenses/>.
-->

**Author:** Mark Mizzi

The recommended method to use `simcommsys-utils` is to install it using [Poetry](https://python-poetry.org/).

On Ubuntu 22.04 or 24.04, Poetry should be installed globally (outside of a venv) using:
``` bash
curl -sSL https://install.python-poetry.org | python3 -
```

`simcommsys-utils` can be added to any pre-existing Poetry project by running
``` bash
poetry add 'ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys-utils.git'
```
in the directory containing the project's `pyproject.toml`.

Otherwise, if you want to use `simcommsys-utils` within a project which does not already have Python code (i.e. you are using Poetry simply to access `simcommsys-utils`), you can use the following `pyproject.toml` as a template for your project:
``` toml
[tool.poetry]
name = "simulations"
version = "0.1.0"
description = "Repo for Simcommsys simulator files and results"
# change this to your name and email
authors = ["Mark Mizzi <mark.mizzi.19@um.edu.mt>"]
# license you are using with your project
license = "GPLv2"
# location of README
readme = "README"
# Indicates to poetry that this project is not a Python package
# i.e. we are using Poetry for dependency management only
package-mode = false

[tool.poetry.dependencies]
python = "^3.10"
simcommsys-utils = { git = "ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys-utils.git" }

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

After placing this in the root directory for your project, simply install `simcommsys-utils` by running:
```bash
poetry install
```

The auto-generated `poetry.lock` should be committed to your repository as it contains versioning constraints for transitive dependencies.