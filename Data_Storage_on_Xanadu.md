# Data management guidelines for the Xanadu cluster

## What storage is available to me on Xanadu?

- Each user home directory has 2TB of storage. 
- Principal investigators can request a 10TB lab directory
- Projects using Nanopore data generated in the CGI can be housed in a separate directory. Inquire if you are generating these data. 
- When you are no longer actively using data, it can be archived. Please request archive space when you are ready. 

## How do I transfer data to and from Xanadu?

- We have a whole tutorial section devoted to this on our [website](https://bioinformatics.uconn.edu/resources-and-events/tutorials-2/)!

## I'm running out of space! What should I do?

Many Xanadu users could save space by checking their working directories for the following issues:

- _Make sure that all of your raw sequence data (fastq and fasta format) files are gzip compressed._ Most bioinformatic applications can handle compressed data, and those that are limited by read/write speed will actually run **faster** using compressed data. 
- _Make sure that all of your reference sequence alignments (SAM files) are compressed (into BAM files)_. Lots of software writes uncompressed SAM by default, but BAM files can be 5-10x smaller, depending on the type of data. 
- _Delete intermediate files from analysis pipelines._ Does your NGS sequence analysis pipeline go something like this? Trim fastqs -> align fastqs -> sort SAM -> mark duplicates in SAM -> add read groups to SAM -> compress to bam -> index? If you do this, you may have generated 5 copies of your entire dataset. Delete all those intermediate files! 
- _Archive old data_. If you're no longer actively analyzing a dataset, you can request archive space to store it in. Archived data will not count against your storage allocation. 
- _Delete old data_. If you have published a dataset, uploaded it to the Sequence Read Archive at the NCBI, and have no concrete plans to revisit it in the near future, consider removing it entirely from Xanadu. 

