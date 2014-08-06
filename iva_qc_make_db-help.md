## Default database

Build a database in a new directory called
`Database_dir` with:

    iva_qc_make_db Database_dir

This script will download all required data and uses Kraken's default, which
is to get all viruses from RefSeq. If it dies then on restarting it,
it will try to continue from the last successful stage.

## Custom database

You can add your own references to the Kraken default database using Genbank
IDs or GI numbers. These must be put into a file, with one line corresponding
to one reference genome.
Each line should have at least one ID, with IDs separated by whitespace.
For example, suppose you want to add a flu genome whose 8 segments had
IDs 1 2 3 4 5 6 7 8, and a different genome with just one Genbank record
with ID 9. The file would look like this:

    1 2 3 4 5 6 7 8
    9

Make the database by running:

    iva_qc_make_db --add_to_ref ids_file Database_dir

Now you can use it with the script `iva_qc` using 
the option `--ref_db Database_dir`.

If you only want your chosen genomes and no sequences from RefSeq, then
use the `--skip_viruses` option. For example:

    iva_qc_make_db --skip_viruses --add_to_ref ids_file Database_dir

## Other options

##### `--threads INT`
Number of threads to use in all Kraken calls.
Default: 1.

##### `--minimizer_len INT`
Number to pass to kraken-build minimizer_len option.
Default: 13.

##### `--max_db_size INT`
Number to pass to kraken-build max_db_size option.
Default: 3.

##### `--verbose`
Be verbose.

##### `--version`
Show program's version number and exit.

