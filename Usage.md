# Converting between parity check matrix formats

The `convert-pchk` subcommand can be used to convert LDPC parity check (or generator) matrices from one format to another.

For example,
``` bash
poetry run simcommsys-utils convert-pchk \
   --from-format flat --to-format simcommsys \
   --values-method random --random-seed 0 --in-delimiter ',' \
   Codes/H_N_16200_M_9720_K_6480_DVB_S2.csv Codes/H_N_16200_M_9720_K_6480_DVB_S2.txt
```
converts a parity check matrix in flat CSV format to a representation which can be used in a Simcommsys system file.

The input and output formats for this command are specified using `--from-format` and `--to-format` respectively.

The currently supported formats are:
- `flat`: The parity check matrix is specified in full in a CSV-like text file, with one row per line of the file. The delimiter used to separate elements within a row is specified using `--in-delimiter`, and is `','` by default. Ideally each element in the input file is an integer, but the tool also supports whole numbered floats.
- `simcommsys`: This is the format used in Simcommsys.
- `alist`: This is the format developed by MacKay and described [here](http://www.inference.org.uk/mackay/codes/alist.html). In addition we also support an extension of this format for non-binary codes, where each non-zero element in a row/column is specified after its index in the alist file. If the input file is in `alist` format, the tool auto-detects whether or not the given file specifies a non-binary code.

# Making LDPC systems

# Making simulators and timers

# Running jobs