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
- `flat`: The parity check matrix is specified in full in a CSV-like text file, with one row per line of the file.
- `alist`: This is the format developed by MacKay and described [here](http://www.inference.org.uk/mackay/codes/alist.html). In addition we also support an extension of this format for non-binary codes, where each non-zero element in a row/column is specified after its index in the alist file.
- `simcommsys`: This is the format used in Simcommsys.

## `flat` format

Parity check matrices in flat text format have one line per row of the matrix, with each line containing the elements of a row separated by some delimiter. For example, a text file containing
``` txt
1,1,0,1,1,0,0
1,0,1,1,0,1,0
0,1,1,1,0,0,1
```
specifies the parity check matrix of the 7-4 Hamming code, with the delimiter being `','`. 

The delimiters of input and output files in flat format used with `simcommsys-utils convert-pchk` can be specified using `--in-delimiter` and `--out-delimiter` respectively.

In addition, the tool also supports specifying that an input is a transpose of the parity check matrix, or that the desired output is the transpose, with the options `--in-transpose` and `--out-transpose` respectively.

If `--from-format` is not `flat`, the options `--in-delimiter` and `--in-transpose` are ignored if they are specified. Similarly if `--to-format` is not `flat`, the options `--out-delimiter` and `--out-transpose` is ignored.

The non-zero elements in a flat format input file can also be specified using whole-numbered floats, e.g. the input:
``` txt
1.000e+00,1.000e+00,0.000e+00,1.000e+00,1.000e+00,0.000e+00,0.000e+00
1.000e+00,0.000e+00,1.000e+00,1.000e+00,0.000e+00,1.000e+00,0.000e+00
0.000e+00,1.000e+00,1.000e+00,1.000e+00,0.000e+00,0.000e+00,1.000e+00
```
is equivalent to the example given above. It is ideal to avoid using floats in this way as the elements of a parity check matrix are from some Galois binary extension field, which are best represented by (unsigned) integers.

## `alist` format

The `alist` format was first introduced by MacKay as a memory-efficient representation of binary large parity check matrices. The original format is specified [here](http://www.inference.org.uk/mackay/codes/alist.html).

For example, the parity check matrix of the 7-4 Hamming code is given by
``` txt
7 3
3 4
2 2 2 3 1 1 1
4 4 4
1 2
1 3
2 3
1 2 3
1
2
3
1 2 4 5
1 3 4 6
2 3 4 7
```

Davy extended the format originally introduced by MacKay in order to represent non-binary parity check matrices. This requires us to specify the non-zero values themselves rather than just their position, as there is more than one non-zero element in every non-binary Galois field.

In Davy's format, the rows of per-column and per-row indices are replaced by rows of pairs of index and value.
For example, the parity check matrix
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
in Davy's format.

If `--from-format` is `alist`, `simcommsys-utils convert-pchk` automatically detects whether the given input file has the original format introduced by MacKay, or Davy's extension.

When `--to-format` is `alist`, `simcommsys-utils convert-pchk` will check whether or not the largest non-zero value in the parity check matrix being converted is `1`. If this is the case, a binary alist file in MacKay's original format is produced. Otherwise Davy's format is used.

## `simcommsys` format

`simcommsys` is the representation used internally by Simcommsys. It has some similarity with the `alist` format.

# Making LDPC systems

# Making simulators and timers

# Running jobs