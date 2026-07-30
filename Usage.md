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

# Converting between parity check matrix formats

The `convert-pchk` subcommand can be used to convert LDPC parity check (or
generator) matrices from one format to another.

For example,
``` bash
poetry run simcommsys-utils convert-pchk \
   --from-format flat --to-format simcommsys \
   --values-method random --random-seed 0 --in-delimiter ',' \
   Codes/H_N_16200_M_9720_K_6480_DVB_S2.csv Codes/H_N_16200_M_9720_K_6480_DVB_S2.txt
```
converts a parity check matrix in flat CSV format to a representation which can
be used in a Simcommsys system file.

The input and output formats for this command are specified using
`--from-format` and `--to-format` respectively. The currently supported formats
are:
- `flat`: The parity check matrix is specified in full in a CSV-like text file,
  with one row per line of the file.
- `alist`: This is the format developed by MacKay and described
  [here](http://www.inference.org.uk/mackay/codes/alist.html). In addition we
  also support an extension of this format for non-binary codes, where each
  non-zero element in a row/column is specified after its index in the alist
  file.
- `simcommsys`: This is the format used in Simcommsys.

## `flat` format

Parity check matrices in flat text format have one line per row of the matrix,
with each line containing the elements of a row separated by some delimiter. For
example, a text file containing
``` txt
1,1,0,1,1,0,0
1,0,1,1,0,1,0
0,1,1,1,0,0,1
```
specifies the parity check matrix of the 7-4 Hamming code, with the delimiter
being `','`.

The delimiters of input and output files in flat format used with
`simcommsys-utils convert-pchk` can be specified using `--in-delimiter` and
`--out-delimiter` respectively. In addition, the tool also supports specifying
that an input is a transpose of the parity check matrix, or that the desired
output is the transpose, with the options `--in-transpose` and `--out-transpose`
respectively. If `--from-format` is not `flat`, the options `--in-delimiter` and
`--in-transpose` are ignored if they are specified. Similarly if `--to-format`
is not `flat`, the options `--out-delimiter` and `--out-transpose` is ignored.

The non-zero elements in a flat format input file can also be specified using
whole-numbered floats, e.g. the input:
``` txt
1.000e+00,1.000e+00,0.000e+00,1.000e+00,1.000e+00,0.000e+00,0.000e+00
1.000e+00,0.000e+00,1.000e+00,1.000e+00,0.000e+00,1.000e+00,0.000e+00
0.000e+00,1.000e+00,1.000e+00,1.000e+00,0.000e+00,0.000e+00,1.000e+00
```
is equivalent to the example given above. It is ideal to avoid using floats in
this way as the elements of a parity check matrix are from some Galois binary
extension field, which are best represented by (unsigned) integers.

## `alist` format

The `alist` format was first introduced by MacKay as a memory-efficient
representation of binary large parity check matrices. The original format is
specified [here](http://www.inference.org.uk/mackay/codes/alist.html).

For example, the parity check matrix of the 7-4 Hamming code is given by
``` txt
# N M
7 3
# [max. no. of non-zeros in a column] [max. no. of non-zeros in a row]
3 4
# no. of non-zeros in each column
2 2 2 3 1 1 1
# no. of non-zeros in each row
4 4 4
# positions of non-zeros in each column
1 2
1 3
2 3
1 2 3
1
2
3
# positions of non-zeros in each row
1 2 4 5
1 3 4 6
2 3 4 7
```

Davey extended the format originally introduced by MacKay in order to represent
non-binary parity check matrices. This requires us to specify the non-zero
values themselves rather than just their position, as there is more than one
non-zero element in every non-binary Galois field. In Davey's format, the rows
of per-column and per-row indices are replaced by rows of pairs of index and
value. For example, the parity check matrix
$$
\begin{pmatrix}
6 & 3 & 0 & 7 & 1 & 0 & 0 \\
2 & 0 & 4 & 3 & 0 & 5 & 0 \\
0 & 7 & 5 & 3 & 0 & 0 & 3
\end{pmatrix}
$$
is represented by
``` txt
7 3
3 4
2 2 2 3 1 1 1
4 4 4
1 6 2 2
1 3 3 7
2 4 3 5
1 7 2 3 3 3
1 1
2 5
3 3
1 6 2 3 4 7 5 1
1 2 3 4 4 3 6 5
2 7 3 5 4 3 7 3
```
in Davey's format.

If `--from-format` is `alist`, `simcommsys-utils convert-pchk` automatically
detects whether the given input file has the original format introduced by
MacKay, or Davey's extension.

When `--to-format` is `alist`, `simcommsys-utils convert-pchk` will check
whether or not the largest non-zero value in the parity check matrix being
converted is `1`. If this is the case, a binary alist file in MacKay's original
format is produced. Otherwise Davey's format is used.

## `simcommsys` format

`simcommsys` is the representation used internally by Simcommsys. It has some
similarity with the `alist` format. For example a file containing:
``` txt
# Length (n)
7
# Number of parity checks (m)
3
# Maximum col weight
3
# Maximum row weight
4
# Non-zero values (ones|random|provided)
provided
# Column weights
7
2 2 2 3 1 1 1
# Row weights
3
4 4 4
# Per column positions (and perhaps values)
## Indices of non-zero elements in column 1
2
1 2
## Values of non-zero elements in column 1
2
6 2
## Indices of non-zero elements in column 2
2
1 3
## Values of non-zero elements in column 2
2
3 7
2
2 3
2
4 5
3
1 2 3
3
7 3 3
1
1
1
1
1
2
1
5
1
3
1
3
```
represents the non-binary parity check matrix given above in `simcommsys`
format.

Note that unlike in `alist` format, each line containing a variable number of
elements is preceded by a line with a single number indicating how many elements
are present. Note that unlike the `alist` format, the per-row indices of
non-zero elements are not included, as these can be derived from the per-column
indices. Note also that unlike in Davey's format, non-binary elements are
provided in a separate line beneath the line containing the corresponding
indices.

The line containing `provided` in the example above specifies how non-zero
values of the parity check matrix are obtained and supports the following
options:
- `ones` means that every non-zero element in the parity check matrix is 1 (the
  field unit element).
- `random` means that every non-zero element in the parity check matrix is a
  randomly selected non-zero element in the Galois field. If this option is
  chosen, the random seed must be specified in a separate line below it.
- `provided` means that every non-zero element in the parity check matrix is
  specified in the file itself. Unless this option is specified, the file should
  NOT contain any rows with non-zero values, as shown in the example above.

If `simcommsys` is the required output format, the two flags `--values-method`
and `--random-seed` can be used to choose between `ones`, `random` or `provided`
in the output file, and the random seed used for generating random values
respectively. Both arguments are ignored if the output format is not
`simcommsys`, while the latter format is ignored if `--values-method` is not
specified as `random`.

# Checking validity of a parity check matrix file

The `check-pchk` command can be used to check the validity of an input parity
check matrix file. Many of the arguments are analogous to arguments for
`convert-pchk`.

# Making LDPC systems

It is often useful to test a particular LDPC code using a variety of
communication systems. `simcommsys-utils` supports this by providing a way of
combining LDPC codes (in Simcommsys format) and system templates into a single
system file using the `simcommsys-utils make-ldpc-systems` command.

A system template consists of a text file which contains all components of a
Simcommsys system file apart from the LDPC code itself. For example a text file
with the contents:
``` txt
commsys<{gf},vector>
# Version
1
# Single channel?
1
## Channel
qsc<{gf}>
## Modem
direct_blockmodem<{gf},vector,double>
## Mapper
map_straight<vector,double>
```
represents a communication system with a q-ary symmetric channel. This example
also illustrates the use of the `{gf}` placeholder; this will get substituted
with an actual value for the Galois field supplied using the `--gf` argument
(set by default to the binary field `gf2`).

It is not always necessary to use the latter placeholder, for example, the
following text file:
``` txt
commsys<sigspace,vector>
# Version
1
# Single channel?
1
## Channel
awgn
## Modem
mpsk
# Alphabet size in symbols
2
## Mapper
map_straight<vector,double>
```
is a template for a system that uses the AWGN channel with BPSK modulation. In
this case the `--gf` argument is ignored.

The real types (`float` or `double`) used by the LDPC codec can be specified
using an argument `--real-type`, while the sum-product algorithms used can be
specified using an argument `--spa-type`. The currently supported sum-product
algorithms are
- `trad`: This is a reference implementation. It is not efficient and should be
  avoided in practice.
- `gdl`: This is a practical implementation of binary/non-binary LDPC decoding
  on the CPU. It uses Hadamard transform for time complexity speed-up.
- `gdl_cuda`: This is a CUDA C/C++ port of `gdl`.

Multiple types can be provided as arguments to the `--real-type`, `--gf` and
`--spa-type` options; a system file will be created for every possible
combination.

## Example Usage

The following command:
``` bash
poetry run simcommsys-utils make-ldpc-systems \
    --real-type double --real-type float --gf gf2 --gf gf4 --spa-type gdl \
    Codes/Simcommsys Templates/Generic Systems
```
will create one system file for every combination of template file and code file
found in `Templates/Generic` and `Codes/Simcommsys`, and for each combination of
`--real-type`, `--gf` and `--spa-type`. The generated system files will
therefore all use `gdl` as the SPA, and some will use `double`, while others use
`float` as the internal real type for the SPA.

# Making simulators and timers

Simulator files for each system file in a particular directory can be generated
using the `make-simulators` command. The user must specify the type of result
required using the `--resultscollector` option (a typical argument is
`errors_hamming` or `errors_levenshtein`) as well as how input for the Monte
Carlo simulator is generated using the `--input-mode` option. The supported
arguments for the latter option are:
- `zero`: In this case the input to the communication system being simulated is
  always zero.
- `random`: Input to the communication system being simulated is generated
  randomly.
- `user`: The input to the communication system is provided by the user as part
  of the simulator file. In this case the user must edit the simulator file
  generated by `simcommsys-utils` in order to add the required sequence.

If the decoder used in the simulated system is iterative, the user can also
specify whether they want the simulator generated to output results from every
iteration (using the `--analyze-decode-iters` flag; this is the default) or to
output the final result only (using the `--no-analyze-decode-iters` flag).

In a simiular way, users can also generate timer files for each system file in a
particular directory using the `make-timers` command.

In addition, the user must specify the Simcommsys build settings using the
`--build-settings` flag, specifying everything necessary to checkout, build, and
install the required Simcommsys binaries.

## Example Usage

The following command:
``` bash
poetry run simcommsys-utils make-simulators \
    --resultscollector errors_hamming --input-mode random --analyze-decode-iters \
    --build-settings BuildSettings/dev-master-plain-release.yaml \
    Systems Simulators
```
generates a simulator file in the output directory `Simulators` for every system file in `Systems`. The generated simulator will collect error results using the Hamming distance, and the input to the simulated communication system will be random. All iterations of an iterative decoder will be produced as part of the simulation results.

The settings for Simcommsys build process are defined in the YAML file
`BuildSettings/dev-master-plain-release.yaml`, with the following contents:
``` yaml
working_dir: SimCommSys
install_dir: ~/.local/bin/
simcommsys_repo: "ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys.git"
simcommsys_branch: master
build_config: release
build_arch: native
build_use_omp: false
build_use_mpi: false
build_use_gmp: false
build_use_cuda: false
```
In this case, this indicates that we want to check out Simcommsys in the
`SimCommSys` directory, while the binaries will be installed in `~/.local/bin/`,
which happens to be in our path. The `master` branch of Simcommsys will be
obtained in this case from the development repository. Compilation will be
optimised for the machine on which the build process is happening, and none of
the optional libraries will be used. While the working and install directories
need to be specified, the remaining arguments have sensible defaults (master
branch of the public repository, release configuration, native architecture, all
optional libraries included).

The following command:
``` bash
poetry run simcommsys-utils make-timers Systems Timers \
    --build-settings BuildSettings/dev-master-plain-release.yaml
```
generates a timer file in the output directory `Timers` for every system file in
`Systems`.

# Running jobs

Simcommsys jobs are run in a variety of execution contexts, and the logic for
invoking Simcommsys has become rather complex over the years. For this reason,
it makes sense to have a declarative way of invoking Simcommsys which can be
committed to project-specific repositories. `simcommsys-utils` provides this
functionality through the `run-jobs` command which, given a job file (a YAML
file with a certain syntax), invokes Simcommsys from the information in this
file.

## Job file syntax

Job files are YAML files with data split into two main sections:

``` yaml
executor:
    # This section contains data specific to the execution context in which
    # Simcommsys should be run
jobs:
    # This section contains data specific to how Simcommsys is invoked
    # (parameter ranges, error floors, etc...)
```

### Execution context

There are multiple options for populating the `executor` section:

- Running simcommsys jobs locally (on same machine as the `simcommsys-utils`
  invocation and with `-e local` flag specified in Simcommsys), can be done
  using the following syntax:

  ``` yaml
  executor:
      type: local
      workers: <int>
  ```

  where the `workers` parameter specifies the number of parallel workers which
  are used to run a single job group (see below). This parameter is optional
  and defaults to the number of available cores in the system.

  Note that if this execution context is used, the tool will run each job
  group (see below) sequentially, using a number of `multiprocessing` workers
  (as indicated by `workers`) to process the jobs in an individual group.

  Failure in one of the jobs will cause a failure in the entire invocation.

- Running simcommsys jobs using the master-slave system (with both master and
  slave running on the same machine as the `simcommsys-utils` invocation), can
  be done using the following syntax:

  ``` yaml
  executor:
      type: masterslave
      port: <int>
      update_port_if_in_use: <bool>
      workers: <int>
  ```

  where `port` indicates the port number that the simulation server process
  should bind to. If this port is in use, and the `update_port_if_in_use` flag
  is set to True, then the port is incremented until a free port is found. The
  `workers` parameter specifies the number of parallel worker instances of
  simcommsys which are to be started per job, each connecting to the started
  server.

  Note that under this execution context, each Simcommsys job will be run
  sequentially, so as to not consume too many system resources. Pressing
  `Ctrl+C` during execution of a Simcommsys job will stop the entire process.

  Failure of a single job will cause failure of the entire command.

- Running simcommsys jobs in Slurm without using the master-slave system (i.e.
  with the `-e local` flag specified) can be done using the following syntax:

  ``` yaml
  executor:
      type: slurm
      email: <str>
      account: <str>
      cancel_on_failure: <bool>
  ```

  where `email` and `account` specify the email address used for SLURM
  notifications, and the SLURM account used to submit jobs respectively.

  Under this execution context, the tool will submit each Simcommsys job to a
  cluster using `sbatch`. It will not wait for the jobs to finish but will exit.
  Progress on jobs is sent via email by SLURM to the account indicated by
  `email`.

  `cancel_on_failure` is an optional argument which indicates what should happen
  when an `sbatch` invocation fails. By default it is `True`, indicating that
  when a single `sbatch` invocation fails, all previously submitted jobs **in
  the same job group** (see below) will be canceled and the tool will exit. If
  set to `False`, errors in `sbatch` invocations are ignored.

  The point of this option is that if some `sbatch` invocation fails we have no
  easy way of resubmitting just the failed invocation from that group once we
  fix the issue, but we can use the `--group` option (see below) to resubmit
  just that job group.

- Running Simcommsys jobs in Slurm with the master-slave system can be done
  using the following syntax:

  ``` yaml
  executor:
      type: slurm_masterslave
      email: <str>
      account: <str>
      cancel_on_failure: <bool>
      port: <int>
      update_port_if_in_use: <bool>>
      workers: <int>
  ```

  This executor takes a combination of the parameters of `masterslave` and
  `slurm`. Each job is submitted to slurm with a request for a number of CPU
  cores equal to the `workers` parameter, on a single node. The same logic as
  for the `masterslave` executor applies, except that each simulation is
  submitted as a separate SLURM job.

### Specifying jobs

The `jobs` section is split into a number of groups:

``` yaml
jobs:
    groupname1:
        # ...
    groupname2:
        # ...
```

where each group represents one or more similar Simcommsys jobs. For each job
group, the parameters are:
``` yaml
jobs:
    groupname1:
        base_dir: <str>
        glob: <glob-str>
        rgx: <rgx-str>
        output_dir: <str>
        params: <list of list of float>
        param_ranges: <list of str>
        confidence: <float>
        relative_error: <float>
        floor_min: <float>
        # Build parameters
        build_settings:
          working_dir: <path>
          install_dir: <path>
          simcommsys_repo: <url>
          simcommsys_branch: <str>
          build_config: <"release" | "debug" | "profile">
          build_arch: <str>
          build_use_omp: <bool>
          build_use_mpi: <bool>
          build_use_gmp: <bool>
          build_use_cuda: <bool>
```

where each of these parameters have the following meaning:

- `base_dir` is the "base" directory of the input files to Simcommsys. `glob` or
  `rgx` will match files relative to this directory. If `base_dir` is not an
  absolute directory, then it will be considered relative to the directory
  containing the YAML job file. This parameter is optional and if not specified,
  it defaults to the directory containing the YAML job file.

- `glob` is a glob regex string which is used to find simulator files underneath
  `base_dir`. One of `glob` or `rgx` must be specified. If both are specified,
  `rgx` takes precedent and `glob` is ignored.

- `rgx` is a Python regex string which is used to find simulator files
  underneath `base_dir`. One of `glob` or `rgx` must be specified. If both are
  specified, `rgx` takes precedent and `glob` is ignored.

- `output_dir` is the output directory for Simcommsys runs. If not absolute, the
  output directory is considered relative to the directory containing the YAML
  job file. Must be specified.

- `params` is a list of parameter combinations. If specified, then for every
  simulator file matched by `rgx` or `glob`, an individual Simcommsys run is
  invoked with every parameter combination in `params`. Exactly one of `params`
  or `param_ranges` must be specified.

- `param_ranges` is a list of strings containing parameter ranges. Simcommsys
  accepts parameter ranges which obey the syntax
  `"<start>:<step>:<stop>:arithmetic"` or `"<start>:<step>:<stop>:geometric"`
  where `<start>`, `<step>`, and `<stop>` are floats. If specified, then each
  simulator file matched by `rgx` or `glob` is invoked a single time with the
  parameters specified in `param_ranges`. Exactly one of `params` or
  `param_ranges` must be specified.

- `confidence` is the value of the `--confidence` Simcommsys parameter that each
  simulation in the group is invoked with. Must be specified.

- `relative_error` is the value of the `--relative-error` Simcommsys parameter
  that each simulation in the group is invoked with. Must be specified.

- `floor_min` is the value of the `--floor-min` Simcommsys parameter that each
  simulation in the group is invoked with. Must be specified.

- `working_dir` is the working directory where Simcommsys will be cloned and
  built. Normally this will be either an ignored subfolder of your project repo,
  or somewhere in your home directory, common to all projects using Simcommsys.
  Must be specified.

- `install_dir` is the directory where Simcommsys binaries will be installed.
  Normally this will be either a temporary folder (i.e. under /tmp) or somewhere
  on the computational node's local storage. Must be specified, and is usually
  in your path (but doesn't have to be).

- `simcommsys_repo` is the source URL for Simcommsys. Defaults to the official
  public repository, but can be set manually to the development repo or a
  personal fork.

- `simcommsys_branch` is the branch (or commit reference) to be checked out.
  Defaults to master, but can be set to another branch, tag, or hash of a
  specific commit.

- `build_config` is the Simcommsys build configuration (release | debug |
  profile). Used to specify which configuration of the simulator libraries and
  binary need to be built and used. Defaults to release.

- `build_arch` is the Simcommsys build architecture. Used to specify which
  architecture to optimise for when building the simulator libraries and binary.
  Defaults to native (i.e. the architecture of the node in use).

- `build_use_omp` is a flag to allow use of OpenMP features in Simcommsys.
  Defaults to True.

- `build_use_mpi` is a flag to allow use of OpenMPI features in Simcommsys (if
  available). Defaults to True.

- `build_use_gmp` is a flag to allow use of GnuMP features in Simcommsys (if
  available). Defaults to True.

- `build_use_cuda` is a flag to allow use of CUDA features in Simcommsys (if
  available). Defaults to True.

In addition, at the end of each job group the user can/must specify a number of
parameters that are specific to the execution context, and detail further
constraints on jobs in the group. These parameters depend on the execution
context:

- If `executor.type` is `local`, available parameters are:
    ``` yaml
    jobs:
        groupname1:
            # ...
            memlimit_gb: <int | None>
    ```

    where `memlimit_gb` specifies the maximum memory usage. Note that this
    parameter is optional and by default no limit is set.

- If `executor.type` is `masterslave`, available parameters are:
    ``` yaml
    jobs:
        groupname1:
            # ...
            memlimit_gb: <int>
            port: <int | str>
            update_port_if_in_use: <bool>
            workers: <int | str>
    ```

    where `memlimit_gb`, `port` and `workers` specify the maximum memory usage
    (per worker in GB), the TCP port used by the master, and the number of
    slaves respectively. If the `update_port_if_in_use` flag is True, then the
    port is incremented as necessary until a free port is found.

    Note that `memlimit_gb` is optional and has the default value of `None`
    (meaning no limit on memory usage is set). `workers` is also optional
    defaults to the number of available cores.

- If `executor.type` is `slurm`, available parameters are:
    ``` yaml
    jobs:
        groupname1:
            # ...
            partition: <str>
            gres: <list of str>
            memlimit_gb: <int>
            timeout_mins: <int>
            nodelist: <list of str | str | None>
    ```

    where each parameter has the following meaning:
    - `partition`: The SLURM partition used.
    - `gres`: A YAML list of strings specifying generic resources that should be
      allocated to the SLURM job. Contact your cluster administrator to see what
      valid strings can be supplied to this parameter. Optional, by default it
      is set to `None`.
    - `memlimit_gb`: The maximum memory usage assigned to each SLURM job.
    - `timeout_mins`: The maximum running time for the SLURM job in minutes.
    - `nodelist`: The list of nodes (or a single node) which the SLURM job can
      run on. **Note** that due to a quirk in how `sbatch` v21 works,
      `simcommsys-utils` assigns Simcommsys jobs to nodes in `nodelist` itself
      rather than delegating this work to the `sbatch` scheduler. This may
      result in non-optimal node assignment. This parameter is optional and has
      a default of `None`, in which case the Simcommsys job can be assigned to
      any node in the cluster.

- If `executor.type` is `slurm_masterslave`, available parameters are a
  combination of the parameters for `masterslave` and `slurm`.

One thing which is not immediately clear from the above is the output filename
for each run of the simulator.

If the `param_ranges` option is specified, there is just one run of Simcommsys
for every simulator file matched by `rgx` or `glob`, and the results are output
to a file with the same filename as the simulator file but ending with `.json`
instead of `.txt`. (The results file is always placed underneath `results_dir`.)

On the other hand, if `params` is specified, there is one Simcommsys run for
every parameter combination for every simulator file. In this case, the output
filename consists of the simulator file (sans the `.txt` suffix), followed by
`.`, followed by a `_`-seperated list of the parameters in the combination (in
scientific format), followed by `.json`.

When using SLURM (without the master-slave system), each SLURM job is named in a
similar manner to the results file of the corresponding Simcommsys run, except
without the `.json` suffix.

## Running jobs in a job file

In order to run jobs in a certain job file, say `jobs.yaml`, the following
command can be used:

``` bash
poetry run simcommsys-utils run-jobs --config-file jobs.yaml
```

If you only wish to run only certain specific groups from `jobs.yaml`, you can
use the `--group` option to specify the groups you want to run. For example if
`jobs.yaml` contains three groups `ecc-timers`, `ecc-sims`, and `mod-timers`,
you can run just the first two groups by using:

``` bash
poetry run simcommsys-utils run-jobs --config-file jobs.yaml \
    --group ecc-timers --group ecc-sims
```

If you wish to see the commands that will be executed to start/run the
Simcommsys jobs without actually running them, you can use the `--dry-run`
option:

``` bash
poetry run simcommsys-utils run-jobs --config-file jobs.yaml --dry-run
```

Note that when using the SLURM execution contexts, it is expected that these
commands are run from the head node (the node from which SLURM jobs can be
submitted using `sbatch`).
