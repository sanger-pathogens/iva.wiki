## Examples

The script `iva_qc` needs a reference genome that is used to compare
with the assembly. It also needs read pairs, given in the same way as when
assembliing. If you supply your own EMBL files:

    iva_qc --embl_dir /dir/of/embl/files/ -f reads_1.fq -r reads_2.fq assembly.fasta prefix_of_output_files

Alternatively, the closest reference to the input assembly can be found
automatically (using Kraken).
See the [[iva_qc_amke_db help page|iva_qc_make_db-help]] for instructions
for how to make a database.

Once you have made the database,
you can use it with the QC script by running:

    iva_qc --ref_db Database_dir -f reads_1.fq -r reads_2.fq assembly.fasta prefix_of_output_files

## To make an annotated assembly

RATT is run as part of `iva_qc`. The default behaviour is to delete most
intermediate files to save space,
including the `*.embl` files made by RATT. If you want
these files, so that you have an annotated assembly, then either:

 * run `iva_qc --noclean`, which will not delete any files
 * or after running the script, you can regenerate the RATT output with
    `cd out_prefix.ratt/ && bash run.sh`.

All the RATT files will be in the directory `out_prefix.ratt/`. You probably want
the ones called `*.final.embl`.