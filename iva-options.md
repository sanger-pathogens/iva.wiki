## Required options

You must give paired reads either as two separate
files with

    -f reads_1.fastq -r reads_2.fastq

or in a single interleaved file with

    --fr reads.fastq

and you must give an output directory. So the minimal usage is either:

    iva -f reads_1.fastq -r reads_2.fastq Ouptut_dir

or:

    iva --fr reads.fastq  Ouptut_dir

***

## Input/Output
##### **`--keep_files`**
Keep intermediate files, which could be many!
By default, everything is deleted and the only
output files are the contigs FASTA file `contigs.fasta`
and an a file `info.txt` that has how IVA was run and
versions of all third-party programs it used.

##### `--contigs filename[.gz]`
You can give a file of contigs that IVA will try to extend,
instead of generating a _de novo_ assembly.
This option is incompatible with `--reference`.
See also `--make_new_seeds` and `--ctg_first_trim`.

##### `--reference filename[.gz]`
You can provide a reference genome, in which case
IVA will try to assemble one contig per sequence in
this file. For each reference sequence it will
generate a seed sequence from the reads mapped to the
middle 500bp of the reference sequence.
This option is incompatible with `--contigs`.

##### `-v` or `--verbose`
Be verbose by printing messages to stdout.
Use up to four times for increasing verbosity.
You probably don't want to go above 2. 4 is meant for
debugging.

***

## Miscellaneous options
##### `-i INT` or `--max_insert INT`
Maximum insert size (includes read length). Reads with
inferred insert size more than the maximum will not be
used to extend contigs. Default: 500.

##### `-t INT` or `--threads INT`
Number of threads to use. 
More than one thread can be used when preprocessing the reads and
when running SMALT mapping.
Default: 1.

***

## Read trimming
##### `--trimmomatic FILENAME`
Provide the location of trimmomatic.jar file to enable
read trimming before assembly. This option is
required if `--adapters` is used.

##### `--adapters FILENAME`
FASTA file of adapter sequences to be trimmed off
reads. If used, you must also use `--trimmomatic`.
Default: use adapters file bundled with IVA.

##### `--min_trimmed_length INT`
Minimum length of read after trimming. Only applies
if `--trimmomatic` is used.
Default: 50.
***

## Advanced: SMALT mapping
##### `-k INT` or `--smalt_k INT`
The kmer hash lngth used when mapping reads
with SMALT (the `-k` option in `smalt index`.
Higher numbers will increase speed at the cost of reduced
sensitivity.
Default: 19.

##### `-s INT` or `--smalt_s INT`
The kmer hash step length when mapping reads
with SMALT (the `-s` option in `smalt index`).
Higher numbers will increase speed at the cost of reduced
sensitivity.
Default: 11.

##### `-y FLOAT` or `--smalt_id FLOAT`
The minimum identity threshold for mapping to be reported
by SMALT (the `-y` option in `smalt map`).
This must be between 0 and 1. The default of 0.5 means that
half of each read must map. This means that up to half of
each read could hang off the end of a contig, so half of the
read can be used to extend a contig.
Default: 0.5.

***

## Advanced: contigs and extending
##### `--ctg_first_trim INT`
Number of bases to trim off the end of every contig
before extending for the first time. Only relevant
if `--contigs` is used. Default: 25.

##### `--ctg_iter_trim INT`
During iterative extension, number of bases to trim
off the end of a contig when extension fails (then try
extending again before generating a new seed).
Default: 10.

##### `--ext_min_cov INT`
Minimum kmer depth needed to use that kmer to extend a
contig. Default: 5.

***

## Advanced: seed generation
Under construction

