# SLURM Resource Request Guidelines

1.    [How many (and which) resources should I request?](#how-many-and-which-resources-should-i-request)
2.    [What are the consequences of asking for the wrong resources?](#What-are-the-consequences-of-asking-for-the-wrong-resources)
3.    [How do I decide what to request?](#How-do-I-decide-what-to-request)
       - [Tasks](#the-number-of-tasks)
       - [Nodes](#the-number-of-nodes)
       - [Tasks](#the-number-of-tasks)
       - [Nodes](#the-number-of-nodes)
       - [Cores](#the-number-of-cores)
       - [Memory](#the-quantity-of-memory)
       - [Partition](#the-partition)
       - [Quality of Service (qos)](#the-quality-of-service)
       - [Node Features with SLURM Constraints](#request-node-features-by-using-slurm-constraints)
4.    [Array Jobs](#for-array-jobs)
5.    [After the job finishes: did you request the right resources?](#after-the-job-finishes-did-you-request-the-right-resources)
6.    [Examples](#a-few-examples)

## How many (and which) resources should I request?

When you submit a job to the SLURM job scheduler on the Xanadu cluster, you must specify how many resources (nodes, cpus, memory) you need and which partition to submit to. But how to decide? This document will give new users some brief guidance. For more in-depth information on using the Xanadu cluster, see [here](https://bioinformatics.uconn.edu/resources-and-events/tutorials-2/xanadu/).

## What are the consequences of asking for the wrong resources? 

Why should you care? Why not just copy the same SLURM header from script to script and only worry about it when a job fails? 

Xanadu is a community resource. X users submit Y jobs per month. There can sometimes be a significant wait for jobs to begin running. Submitting jobs with inaccurate resource requests can tie things up unnecessarily and cause problems with job scheduling, wait times and time to completion.

- When you run a job and request too many resources:
	- When the cluster is busy, wait times are unnecessarily extended for everyone. If you only need 1 CPU but request 30, 29 CPUs will sit idle while your job runs. 
	- You personally will wait longer for your job to run. To fairly allocate resources among users, job priority is lowered for jobs from users consuming many resources. 
- When you run a job and request too few resources: 
	- Your job may grind nearly to a halt and take a very long time to complete. 
	- Your job may fail, requiring you to resubmit it. 
	- The job scheduler may oversubscribe the node you are on, leading to the above problems. 


## How do I decide what to request? 

Ok, now that you're 100% convinced that for the benefit of yourself and the entire Xanadu community you need to try your best to accurately tailor your resource requests for each job, how are you supposed to do that? 

Well, the answer to this _can_ get complicated, but for most common use-cases in bioinformatics, it really isn't. 

To start with, here is a typical slurm header which specifies the details of a job submission:

```bash
#!/bin/bash 
#SBATCH --job-name=MY_JOB
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 10
#SBATCH --mem=20G
#SBATCH --partition=general
#SBATCH --qos=general
#SBATCH --mail-user=MY_EMAIL@uconn.edu
#SBATCH --mail-type=ALL
#SBATCH -o %x_%j.out
#SBATCH -e %x_%j.err
```

There are five lines in there that control the resources requested. You should consider their settings for **every job you submit**. 

```bash
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 10
#SBATCH --mem=20G
#SBATCH --partition=general
#SBATCH --qos=general
```

### The number of tasks

`-n`: The number of _tasks_ you will run. A single number. These are tasks to be scheduled by SLURM and you invoke them using the SLURM command `srun`. They aren't lines in your script, or anything else like that. This option only applies if you use `srun` more than once within the script you submit using `sbatch`. If you don't use `srun` more than once, or at all, leave this at 1, or leave it out (the default is 1). 

### The number of nodes

`-N`: The number of _nodes_ you are requesting. Xanadu currently has 46 nodes, each with between 36 and 64 CPUs. You can think of nodes as individual computers that are all wired together to make up the cluster, and the CPUs as processing units that can operate independently, or be easily harnessed together for harder tasks. For _most cases_ you will want to specify this as 1. 

To explain: There are two ways that software packages are commonly parallelized. In the simplest, the software can use many CPUs within a single computer. This is how most 'multithreaded' software is written. If you are running something that has an option for how many 'threads' to use, it refers to this kind of parallelization. In the second, parallelization occurs on such a large scale that many nodes must coordinate their computation. This is not common in bioinformatics, and if you are a beginning user, you are unlikely to use software that does this. 

So, if you wish to use typical parallelized (a.k.a. multithreaded) software, you most likely want to set this number to 1. If you don't specify it, then the number of CPUs you request (see below) may be allocated across nodes. As an example, if you wanted to run the short read aligner `bwa`, using 12 cores (a.k.a. threads a.k.a. CPUs) to speed it up, your command might look like this:

```bash
bwa mem -t 12 reference.fa sample.1.fq sample.2.fq -o sample.sam
```
The `-t 12` indicates you want to use 12 cores. If you don't specify `-N 1`, then your job may be allocated 6 cores on node xanadu-04 and 6 cores on xanadu-05. Then `bwa` will only run on one of those nodes and only use 6 cores. The other 6 cores will sit idle because `bwa` is not written so that it can coordinate parallel computations across nodes. 

### The number of cores

`-c`: The number of _cores_ you are requesting (for our purposes cores and threads are the same thing). This is the number of parallel processes that are going to be run during your job. This number is likely to change for every job you submit. Some programs can use multiple cores simultaneously, and sometimes you may want to run a program multiple times in parallel (using GNU parallel, for example). An example of a program that can use multiple cores is the aligner `boa`. If you wanted to run `bwa` with 12 cores (or threads) as above, you would specify `-c 12`. If you fail to specify `-c 12`, then even though you tell `bwa` to use 12 cores, it won't be able to. If you specify `-c 12` in your SLURM header but fail to tell `bwa` to use 12 cores by using the flag `-t 12` in the `bwa` command line then `bwa` will only use 1 core and 11 will sit idle. 

It is critically important that when using multithreaded software, you tell **both** SLURM and the software how many cores to use. 

How many cores should you request? If you're running a single process, as in this example, set `-c 12`. A general rule of thumb is that you should allocate the maximum number that your script will use at once. If you did something a little more complicated with `bwa`, piping the alignments to two other processes to mark duplicates and sort them, e.g.:

```bash
bwa mem -t 12 reference.fa sample.1.fq sample.2.fq | \
samblaster | \
samtools sort - >sample.sort.sam
```

then because these will all be running at the same time you would want to ask for 12 cores for `bwa` and 1 each for `samblaster` and `samtools`, for a total of `-c 14`. So essentially, you want to ask for the maximum number of cores that you'll be using all at once. 

### The quantity of memory

`--mem`: The quantity of _memory_ requested. The nodes on Xanadu have between 128-256gb for the general partition (see below) and 512gb-1tb for the himem partition. How much memory does your job need? This is a very tricky question, and it can depend on the particulars of not only the software you are using, but also your data. 

Hopefully, the software you are using can give you a sense of how much memory it will need. For example, a genome assembler may tell you that if you have X reads to assemble, then it will require Y memory. This is not always the case, however, and it may not be entirely predictable. 

In cases of high uncertainty, the main approach is to make your best guess and then start the job running. After it gets going, you can enter the compute node and use the command `top` to see how much memory (and CPU) your processes are using. You can do this by first running `squeue`, which will list all your currently running jobs, and the nodes they are running on. Then just do `ssh xanadu-XX` and then `top`. When you ssh into a compute node __you absolutely should not do anything else other than check the status of your running job__. All work done on the cluster needs to be done on resources allocated by SLURM. When you are done checking on your job, be sure to exit. You can also use this strategy to check whether your running jobs are efficiently using the CPU allocation you requested. 	

There aren't hard limits on memory usage, so your process may start using more memory than you asked for. If it is dramatically more, you should cancel the job using `scancel` and resubmit it requesting a higher allocation. 


### The partition

`--partition`: The _partition_ you are requesting. The nodes on the Xanadu cluster are partitioned into sets with different characteristics. You can see these using `sinfo` which lists the sets and their membership. You will notice these sets are overlapping. Most jobs will run on the "general" partition. Some jobs may have specific requirements that require you to use other partitions. One example of this is variant calling with GATK; it is much slower on amd processors. So to avoid having a GATK run assigned to one of these processors you would use `--partition=xeon`. Memory intensive tasks (those requiring more than 256gb of memory) will need to be submitted to one of the high memory partitions. 

### The quality of service

`--qos`: Each partition has an associated quality of service. If you submit to the general, amd or xeon partitions you should set `--qos=general`. If you submit to the himem partitions you should set `--qos=himem`. For a listing of partitions and qualities of service see [here](https://bioinformatics.uconn.edu/resources-and-events/tutorials-2/xanadu/#Xanadu_5). 

### Request Node features by using Slurm constraints

As defined in the [SLURM](https://slurm.schedmd.com/archive/slurm-18.08.5/sbatch.html#OPT_constraint) documentation, when a job requires specific hardware features on a compute node, a user may specfiy feature contstraints in their `sbatch` file using the `-C or --contraint` options

```bash
#SBATCH --constraint=<feature list>
```

### Requesting multiple features/constraints

Seperating multiple feature using the logical `AND` and `OR` operators allows the user to specify multiple feature constraints for their job.

Logical Operator | Operator Symbol | Example
:--------------: | :-------------: | -------
AND              | &               | #SBATCH --constraint="cpu_xeon&AVX2"
OR               | \|              | #SBATCH --constraint="opteron_8435\|epyc_7352"

If required, more sopisicated logical constraints may be created using parenthesis and brackets to create grouping of features where parenthesis are used with the `AND` operator and brackets are use with the `OR` operator.

### Example requesting a Xeon node with an M10 GPU
```bash
#!/bin/bash
#SBATCH --job-name=MY_JOB
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 1
#SBATCH --mem=1G
#SBATCH --partition=general
#SBATCH --qos=general
#SBATCH --constraint="cpu_xeon&gpu_M10"
#SBATCH --mail-type=ALL
#SBATCH --mail-user=YOUR.EMAIL@uconn.edu
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err


echo "host name : " `hostname`
nvidia-smi

```

### Feature List

The following features are currently defined in the Xanadu cluster:

Feature        | Description
-------------- | --------------
cpu_amd        | Nodes with AMD CPUs
opteron_6172   | Nodes with AMD Opteron 6172 CPUs
opteron_6274   | Nodes with AMD Opteron 6274 CPUs
opteron_8435   | Nodes with AMD Opteron 8435 CPUs
epyc_7352      | Nodes with AMD Eypc 7352 CPUs
cpu_xeon       | Nodes with Intel Xeon CPUs
xeon_E52660    | Nodes with Intel Xeon E52660 CPUs
xeon_E52697    | Nodes with Intel Xeon E52697 CPUs
xeon_gold_6230 | Nodes with Intel Xeon Gold 6230 CPUs
gpu_M10        | Nodes with NVIDIA Tesla M10 GPUs
gpu_T4         | Nodes with NVIDIA Tesla T4 GPUs
gpu_cc_5.2     | Nodes with GPU CUDA Compute Capability of 5.2
gpu_cc_7.5     | Nodes with GPU CUDA Compute Capability of 7.5
AVX            | Nodes with AVX CPU instruction set
AVX2           | Nodes with AVX2 CPU instruction set
AVX512         | Nodes with AVX512 CPU instruction set
SSE            | Nodes with SSE CPU instruction set
SSE2           | Nodes with SSE2 CPU instruction set
SSE3           | Nodes with SSE3 CPU instruction set
SSE4           | Nodes with SSE4 CPU instruction set
SSE41          | Nodes with SSE41 CPU instruction set
SSE42          | Nodes with SSE42 CPU instruction set
SSE4A          | Nodes with SSE4A CPU instruction set
SSSE3          | Nodes with SSSE3 CPU instruction set

## For array jobs

When submitting an array job, note that the resources should reflect the needs for a single element of the array, not the entire array. So if the array was specified as:

```bash
#SBATCH --array=[1-1000]%20
```

indicating 1000 tasks running 20 at a time, and each task needed 1 processor and 1G memory, you would use `-c 1` and `--mem=1G`, **NOT** `-c 20` and `--mem=20G`. 

## After the job finishes: did you request the right resources?

After your job finishes running, it's a good idea to check and see if you specified an appropriate resource allocation. There are two ways to get this information. First, if you specify `#SBATCH --mail-user=MY_EMAIL@uconn.edu` in the SLURM header, then the following information will be e-mailed to you:

```bash
Job ID: YOUR_JOBID
Cluster: xanadu
User/Group: YOUR_USERNAME/domain users
State: COMPLETED (exit code 0)
Cores: 1
CPU Utilized: 03:15:37
CPU Efficiency: 99.96% of 03:15:42 core-walltime
Job Wall-clock time: 03:15:42
Memory Utilized: 1.45 GB
Memory Efficiency: 1.45% of 100.00 GB
```

Here you can see this user used their CPU allocation in a highly efficient manner, but requested **way** more memory than the job required, using only 1.45% of the requested memory. 

If you don't use the e-mail option in the SLURM header, you can get this exact same report using the command `seff YOUR_JOBID`. 

## A few examples:

___

An example of a job requiring relatively few resources would be mapping short reads to a reference genome using `bwa mem` with 4 cores and 5G memory. Code might look like this, 

```bash
bwa mem -t 4 reference.fa sample.1.fq sample.2.fq -o sample.sam
```

And the requested resources would look like this:

```bash
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 4
#SBATCH --mem=5G
#SBATCH --partition=general
#SBATCH --qos=general
```

Short read mapping is a low-intensity task because for the most part, each read (or read pair) is handled one at a time. 

___

An example of a job that might require slightly more resources is joint variant calling on a multiple individuals. In particular, memory demands can be highly variable among jobs or genomic regions. The amount of memory required scales with **1.** genetic diversity (mostly for standard haplotype and assembly based callers like `freebayes` and `GATK`) and **2.** the sum of read depth across samples. It scales with genetic diversity because the variant caller needs to simultaneously consider many possible haplotypes, and with read depth because all of the reads overlapping a given position must be held in memory and manipulated simultaneously. 

It is worth starting test runs with variant callers to determine their actual memory demands. 

Recent versions of `GATK` run dramatically faster on our xeon parition, so be sure to specify that. 

___

For mapping RNA-seq data to a reference genome `HISAT2` is our most commonly used application. `HISAT2` runs 2-5x as fast on xeon processors, so select the xeon partition. A recent analysis with 30 million Illumina read pairs per sample mapped to the mouse genome ran well with 8 CPU cores and 30G of memory. In the `HISAT2` command, set `-p 8`, and the the SLURM header looks like this:

```bash
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 8
#SBATCH --mem=30G
#SBATCH --partition=xeon
#SBATCH --qos=general
```

Note that even though `--partition=xeon`, we still set `--qos=general`. 
___

We often use `Trinity` to create _de novo_ transcriptomes from RNA-seq data. `Trinity` has high memory requirements, so you must specify the himem partition. It can also use many cores at once (16 is a good number). A typical header would have these options set:

```bash
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 16
#SBATCH --mem=150G
#SBATCH --partition=himem
#SBATCH --qos=himem
```

Note that here both `qos` and `partition` are set to "himem". 

