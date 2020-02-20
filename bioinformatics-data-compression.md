```bash

# general issues with compression:

	# with big data, space can become an issue
	# inefficient use of space effects on users and the community
		# cost
		# time

# dealing with sequence data

	# sequence data is one of the main hogs of disk space on Xanadu
	# high throughput sequence data is highly redundant and compresses really well
	# most (almost all?) programs dealing with HTS data can handle compressed files
	# gzip (and variants) are most commonly used

	# compresss fastq file:
	gzip sequences.fastq
	# result: sequences.fastq.gz

	# decompress: 
	gzip -d sequences.fastq.gz
	# result: sequences.fastq

	# look at first 10 lines:
	zcat sequences.fastq.gz | head

	# using grep, print all lines using starting with SbfI cut site:
	zgrep "^TCGAGG" sequences.fastq.gz
	# OR:
	zcat sequences.fastq.gz | grep "^TCGAGG"
	# OR: 
	bioawk -c fastx '$seq ~ /^TCGAGG/' sequences.fastq.gz
		# must install bioawk first
	# all aligners and assemblers will take gzip compressed fasta/fastq files. 


	# for NON-sequence data htslib is great. 
		# BED files, VCF files, or ANY tabular data with genomic coordinates
		# it allows compressed files to be indexed and rapidly randomly accessed
		# must use bgzip instead of gzip to do indexing. 
		# bcftools also works for compressing, accessing, filtering vcf files. 

	# load htslib
	module load htslib/1.9

	# compress variants using bgzip (block gzip)
	bgzip variants.vcf
	# output: variants.vcf.gz

	# use zcat, zgrep as above, it's still just a gzipped file
	zcat variants.vcf.gz | head

	# use tabix to index
	tabix -p vcf variants.vcf.gz
	# outputs a companion index file: variants.vcf.gz.tbi

	# get a genomic region:
	tabix variants.vcf.gz chr10:1000-2000


	# SAM / BAM files:

	# load samtools
	module load samtools/1.9

	# compress to bam
	samtools view -S -b sequences.sam > sequences.bam
	# index for random access
	samtools index sequences.bam
	# outputs companion file: sequences.bam.bai

	# get reads from a genomic region:
	samtools view sequences.bam chr10:1000-2000



# dealing with intermediate files

	# a MAJOR space waster on the cluster is retention of intermediate files. 
		# a common pipeline:
		# 1. quality trim fastq > trimmed.fastq (2 copies of data now exist)	
		# 2. align to reference genome > sequences.sam (3 copies of data now exist)
		# 3. sort by genome coordinate >sequences.sort.sam (4 copies of data now exist)
		# 4. compress to bam >sequences.sort.bam (5 copies of data now exist)

		# we now have 5 copies of the data. depending on what you're doing, it could be worse. 
			# did you also mark duplicates?
			# did you also add read groups?

		# you can and should delete all these intermediate files. 
		# BUT ALSO: many of them don't even have to be generated in the first place!

		# by using a pipe, you can get alignment, sorting, duplicate marking, adding read groups and compression done
		# in one fell swoop. this saves space and is less work for you AND the cluster, thus saving time. 


# set a variable 'GEN' that gives the location and base name of the reference genome:
GEN=/UCHC/PublicShare/Variant_Detection_Tutorials/Variant-Detection-Introduction-GATK_all/resources_all/Homo_sapiens_assembly38

# execute the pipe:
bwa mem -t 4 -R '@RG\tID:son\tSM:sampleID' $GEN sample.1.fq.gz sample.2.fq.gz | \
samblaster | \
samtools view -S -h -u - | \
samtools sort -T /scratch/sample - >sample.bam

# ARCHIVING DATA

# when you're done with an analysis and don't need the data to be immediately accessible, but aren't yet ready to remove it from the cluster, you can archive it. You can request an archive directory through our help system. Once data are archived, you can't do much with them as access is very slow. To begin new analyses, they need to be moved back to a working directory. 

```