# Internship Naturalis tools
Each XML file defines a tool's inputs, outputs, command and help text.
Some call a Python or R script of the same name; the others invoke the
software listed below directly. The XML files specify BioContainers images.
See the [installation guide](../docs/INSTALL.md) for Galaxy setup and
[TODO.md](../TODO.md) for the three images that still need to be built.

Tool                     | XML file                                               | Script                                               | Software
------------------------ | ------------------------------------------------------ | ---------------------------------------------------- | --------------------------------
CutAdapt                 | [cutadapt.xml](cutadapt.xml)                           |                                                      | CutAdapt
FASTQ to<br>FASTA        | [fastq-to-fasta.xml](fastq-to-fasta.xml)               |                                                      | GNU Awk
FastQC                   | [fastqc.xml](fastqc.xml)                               |                                                      | FastQC
Metadata                 | [metadata.xml](metadata.xml)                           | [metadata.py](metadata.py)                           | Python,<br>pandas,<br>curl
Phyloseq<br>Analysis     | [phyloseq-analysis.xml](phyloseq-analysis.xml)         | [phyloseq-analysis.r](phyloseq-analysis.r)           | R, Phyloseq
PRINSEQ<br>Analysis      | [prinseq-analysis.xml](prinseq-analysis.xml)           |                                                      | PRINSEQ
PRINSEQ<br>Trimmer       | [prinseq-trimmer.xml](prinseq-trimmer.xml)             |                                                      | PRINSEQ
Read Count               | [read-count.xml](read-count.xml)                       |                                                      | GNU Awk
Scientific<br>Name       | [scientific-name.xml](scientific-name.xml)             | [scientific-name.py](scientific-name.py)             | Python,<br>pandas
Taxonomic<br>Accumulator | [taxonomic-accumulator.xml](taxonomic-accumulator.xml) | [taxonomic-accumulator.py](taxonomic-accumulator.py) | Python,<br>pandas,<br>XlsxWriter
UMI<br>isolation         | [umi-isolation.xml](umi-isolation.xml)                 | [umi-isolation.py](umi-isolation.py)                 | Python,<br>VSEARCH

FastQC, PRINSEQ Analysis, Read Count, and Taxonomic Accumulator accept a
list collection and combine its files into one result. Galaxy runs the other
tools once for every file in a collection.

--------------------

Copyright 2018-2026 Jasper Boom. All rights reserved. See LICENSE.md.