From the [preprint](https://www.biorxiv.org/content/10.1101/519637v1):

>"RaGOO can identify and correct both interchromosomal and intrachromosomal chimeric
contigs. Interchromosomal chimeric contigs are contigs which have significant alignments to two distinct
reference chromosomes. ... Intrachromosomal chimeric contigs are contigs which have significant alignments to distance loci on the same reference chromosome."

Please see the methods section of the preprint for more specific details on how inter/intrachromosomal chimeras are broken. From here, I will give a brief tutorial on how to make use of this feature.

## Setup and Execution

First, put all necessary files in the current working directory:

```
ln -s /path/to/contigs.fasta
ln -s /path/to/reference.fasta
ln -s /path/to/genes.gff        # optional
```

Next, chimeric contig correction is invoked with the `-b` flag.

`ragoo.py -b contigs.fasta reference.fasta`

One can also specify a gff file with the `-gff` flag. This ensures that contigs are never broken within a gff feature. This also lifts-over the gff coordinates to the new chimera-broken contigs.

`ragoo.py -b -gff genes.gff contigs.fasta reference.fasta`

## Output

All of the results from chimera breaking can be found in `./ragoo_output/chimera_break`. First, input contigs are aligned to the reference, and those alignments (`inter_contigs_against_ref.paf`) are used to produce an initial set of broken contigs (`<prefix>.inter.chimera.broken.fa`). This initial set only addresses interchromosomal chimeras. Next, the same process is repeated for intrachromosomal breaks (`intra_contigs_against_ref.paf` and `<prefix>.intra.chimera.broken.fa`).

If a gff file was provided, there will also be two lifted-over gff files corresponding to the two aforementioned fasta files (`<prefix>.inter.chimera_broken.gff` and `<prefix>.intra.chimera_broken.gff`). Again, no contig will be broken within a gff feature.

Notably, `<prefix>.intra.chimera.broken.fa` is now the new set of contigs which RaGOO will use for ordering and orienting. That means that the final pseudomolecules are an ordering and orienting of these contigs, and all intermediate output refers to these contig headers. Accordingly, `<prefix>.intra.chimera_broken.gff` is the new set of gff features which should be used for downstream [lift-over](https://github.com/malonge/RaGOO/wiki/GFF-File-Lift-Over).

## Additional Notes

- A given contig can only be broken once during interchromosomal breaking and once during intrachromosomal breaking. If it looks like a contig needs to be broken more than once, I suggest iteratively running RaGOO such that the chimera broken contigs are input contigs in another round of chimera breaking.

- The following hidden parameters can be used to adjust the circumstances under which a contig is broken. 

### Interchromosomal Hidden Parameters

- -p ---- percentage of total reference alignment lengths needed to cover a reference chromosome (5)
- -l ---- minimum length of alignments considered (10000)
- -r ---- total sequence needed to be covered in a reference chromosome (100000)

In otherwords, from the preprint:

"Alignments less than 10 kbp (-l) are removed, and the remaining alignments are unique anchor
filtered [24]. If there are multiple instances where at least 5% (-p) of the total alignment lengths cover at
least 100kbp (-r) of a distinct reference chromosome, a contig is deemed chimeric".

To clarify, the "total alignment lengths" for -p is with respect to the reference chromosome. 

### Intrachromosomal Hidden Parameters

- -l ---- same as for interchromosomal breaking
- -d ---- break contigs with a distance between consecutive alignments, with respect to the reference, larger than this (2000000)
- -c ---- break contigs with a distance between consecutive alignments, with respect to the contig, larger than this (1000000)

Essentially, intrachromosomal chimeras are detected by sorting alignments by reference alignment positions, then calculating the distance between consecutive pairs of alignments with respect to the reference (-d) and the contig (-c). For example, if two alignments are next to each other in sorted order along the reference chromosome, yet they have a distance of 2000001 bp between them (with respect to the reference) the contig will be broken between those two alignments.


[**Back to Wiki Home**](https://github.com/malonge/RaGOO/wiki)