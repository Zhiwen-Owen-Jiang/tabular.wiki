## Doing analysis
To convert a text file into `hail.MatrixTable`:
```
main.py
--make-mt
--out demo_phenotype_from_package
--spark-conf spark_conf.json
--tabular-txt demo_phenotype.txt
```
`--make-mt` (required): the flag for making `hail.MatrixTable`.

`--out` (required): the prefix of output.

`--spark-conf` (required): a spark configuration file in json format.

`--tabular-txt` (required): a white space delimited text file with a header line. The first two columns must be named as `FID` and `IID`. The following columns are variables to be associated with the imaging data.


## Notes
Currently this module does not support data management arguments like `--keep` and `--remove`. Will be provided in the later version.


## Output
- `demo_phenotype_from_package.mt`: a `hail.MatrixTable` of tabular data.