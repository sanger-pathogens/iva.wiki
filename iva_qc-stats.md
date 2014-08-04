This page has an explanation of each of the stats
computed by the script `iva_qc`.


### Basic assembly and reference information
The directory of the reference EMBL files is `ref_EMBL_dir` and the
files it contains are `ref_EMBL_files`.
The following stats are reported.

* `ref_bases`: total length of the reference.
* `ref_sequences`: number of sequences in the reference (i.e.
number of EMBL files).
* `cds_number`: the number of CDSs in the reference.
* `assembly_bases`: total length of the assembly.
* `assembly_sequences`: number of contigs in the assembly
(i.e. number of fasta records in the input file).

### Custom metrics
During QC, before calculating any metrics, the following things
happen:

1. The reads are mapped to the assembly.
2. The reads are mapped to the reference.
3. The assembly and reference are compared using nucmer.
4. All CDSs are extracted from the reference and
compared to the assembly using nucmer.

This gives rise to the following metrics.

* `ref_bases_assembled`: total length of the nucmer hits
in the reference, only counting once any bases that are
in more than one nucmer hit.
* `assembly_bases_in_ref`: as for `ref_bases_assembled`, except
nucmer hits in the assembly.
* `assembly_contigs_hit_ref`: number of contigs that
have a nucmer hit to the reference.
* `ref_sequences_assembled`: number of reference
sequences that have at least 90% of their bases covered
by nucmer hits.
* `ref_sequences_assembled_ok`: a reference sequence of
length `r` is
counted as assembled OK if it has a single nucmer hit
of length `h` to a contig of length `c` with
(i) `0.9 <= h / r <= 1.1` and (ii)  `0.9 <= h / c`
* `ref_bases_assembler_missed`: a base is counted as missed
if it is not covered by a nucmer hit, but has at least 5X read
coverage on both strands.
* `assembly_bases_reads_disagree`: a position in the
assembly where, on each strand, more than half of the
reads are different from the assembled base.
* `assembly_sum_longest_match_each_segment`: for each
segment in the reference, we take the longest matching
contig. The lengths of these contigs are added up.
* `cds_assembled`: as for `ref_sequences_assembled`, but we are
considering CDS sequences instead of contigs.
* `cds_assembled_ok`: as for `ref_sequences_assembled`, but
we are considering CDS sequences instead of contigs. Further,
each assembled CDS must contain an open reading frame of
length at least 90% of the CDS length. This is extremely
stringent and you are probably better off considering
the RATT metrics listed later.


### GAGE metrics
Under construction

### RATT metrics
Under construction