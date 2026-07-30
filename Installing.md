<!--
Copyright (c) 2025-2026 Mark Mizzi, Johann A. Briffa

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

**Authors:** Mark Mizzi, Johann A. Briffa

## Prerequisites

The reference platform for `simcommsys-utils` is the same as for `simcommsys`,
that is, an Ubuntu 24.04 LTS (64-bit) server system. In addition to the
`simcommsys` requirements, the following packages are also necessary:

- Python (`python3`)
- [Poetry](https://python-poetry.org) (`python3-poetry`)

These are all available as packages on the standard Ubuntu repositories.
Support for Ubuntu 22.04 LTS is also currently maintained.

## Using Simcommsys Utilities within your project

`simcommsys-utils` can be added to any pre-existing Poetry project by running
one of the following commands:
``` bash
# for the public version of simcommsys-utils
poetry add 'git@github.com:jbresearch/simcommsys-utils.git'
# for the development version of simcommsys-utils
poetry add 'ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys-utils.git'
```
in the directory containing the project's `pyproject.toml`.

Otherwise, if you want to use `simcommsys-utils` within a project which does not
already have Python code (i.e. you are using Poetry simply to access
`simcommsys-utils`), you can use the following `pyproject.toml` as a template
for your project:
``` toml
[tool.poetry]
# change these to reflect your project details
name = "simcommsys-examples"
version = "0.1.0"
description = "A collection of systems and simulations for the SimCommSys framework."
# change this to your name and email
authors = ["Mark Mizzi <mark.mizzi.19@um.edu.mt>"]
# license you are using with your project
license = "License :: OSI Approved :: GNU General Public License v3 or later (GPLv3+)"
# location of README
readme = "README"
# Indicates to poetry that this project is not a Python package
# i.e. we are using Poetry for dependency management only
# uncomment this if you're using Ubuntu 24.04 LTS or later
#package-mode = false

[tool.poetry.dependencies]
python = "^3.10"
# uncomment the appropriate line below for the public/development repository
# simcommsys-utils = { git = "git@github.com:jbresearch/simcommsys-utils.git" }
simcommsys-utils = { git = "ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys-utils.git", branch = "master" }

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

After placing this in the root directory for your project, simply install
`simcommsys-utils` by running one of the following commands:
```bash
# if you're using Ubuntu 22.04 LTS
poetry install --no-root
# if you're using Ubuntu 24.04 LTS or later
poetry install
```

The auto-generated `poetry.lock` should be committed to your repository as it
contains versioning constraints for transitive dependencies.
