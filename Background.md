## Motivated by Bioinformatics

The number of technologies available for organizing data are far too numerous to mention, but none of them quite fit the needs of bioinformaticians.
While the world of bioinformatics is broad, its most common theme is that datasets are large and do not adhere to strict formats or structures.

The prime exemplar of the theme which motivates this project is genomic data.
When genome sequencers are used to process a DNA sample, they output a randomly ordered collection of genome sequence fragments with associated quality information.
While it may be technically possible to load those sequences into a database, it is far more efficient to store them as a compressed text file in FASTQ format and process them with one of the many algorithms which have been built by researchers to consume this file type.
In many cases the initial processing step for genomic sequence data is to align each sequence fragment against a reference genome and record the position from which it likely originated.
While the resulting dataset contains more structured information than the raw FASTQ, the most efficient way to store and query these enormous datasets is use a binary representation of those alignments (BAM format), or one of its compressed derivatives.

If only it were simple enough to create a dataset manager oriented around compressed BAM files with their standardized format.
After generating those BAM files, bioinformaticians may do any number of interesting things with that data: detecting nucleotide variants, measuring gene expression levels, discovering changes in genome structure, or even identifying epigenetic modifications to individual nucleotides.
Each of those different analyses produce outputs with different inherent structures which may be serialized in a number of formats: CSV, HDF, JSON, and HTML being some of the most common.
To make things even more complex, there are many types of genomic analysis which entirely forego the alignment to BAM format, such as taxonomic profiling, amplicon sequencing, CRISPR screening, etc.

Rather than bemoan the lack of file format standardization, we can focus on the practices and traditions which are generally shared across the discipline.
Each discrete batch of analysis tends to have inputs which include both files and parameters.
The most flexible way to codify a batch of analysis is using a shell script containing one or more commands.
Depending on the goal, the analysis may range in complexity all the way from calling a single executable program all the way up to invoking a workflow manager to preform a series of interconnected steps.
After the analysis is complete a collection of file objects will be created, typically within a single folder.

As a working bioinformatician, I frequently find myself in the position of creating folders, creating a shell script based on something that I've done before, adding in the appropriate reference to the files and parameters that are appropriate for this anlaysis, and running the analysis to create a new dataset.
The BASH Workbench is an attempt to make this type of work easier, for myself and others who work in a similar way.
