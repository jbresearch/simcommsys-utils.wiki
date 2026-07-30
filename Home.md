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

# Simcommsys Utilities

This is a Python package that aids in building Simcommsys systems, timers and
simulation files, and running the corresponding simulations either locally or on
a cluster. We recommend that you use this package to run simulations using
Simcommsys rather than directly interacting with the binaries.

Functionality provided by this package includes:
- Ability to convert between parity check matrix formats
- Ability to build a Simcommsys system file for simulating LDPC codes from
  templates and parity check files (useful if a large number of combinations
  have to be tested)
- Ability to build Simcommsys timer and simulator files from Simcommsys sytem
  files
- Ability to run large numbers of Simcommsys simulations in a variety of
  execution contexts (including support for SLURM) using a declarative YAML
  specification.

This wiki assumes that you are using the common reference platform for
`simcommsys-utils` and `simcommsys`, which is Ubuntu 24.04 LTS (potentially
through WSL). Support for Ubuntu 22.04 LTS is also currently maintained. The
package may work for other distros, but these have not necessarily been tested.
If you encounter any issues, please do get in touch, ideally with a pull request
correcting the issue.

# Installation instructions

For installation instructions, see [Installation instructions](/installing)

# Usage instructions

For usage instructions, see [Usage instructions](/usage)

# Contributing

To see how you can contribute to this project, see [Contributing instructions](/contributing)
