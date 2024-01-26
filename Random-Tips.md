# Random HPC and Bioinformatics Tips
1. [Running batch job on the cluster without writing a script](#-Running-batch-job-on-the-cluster-without-writing-a-script)
2. [Customizing your prompt](#-How-to-customize-your-bash-prompt)

## Running batch job on the cluster without writing a script.
Occasionally one might want to execute a simple command like `mv` `cp`  or anything simple.  So without creating a batch script you can run it on the go using `--wrap`  flag.
```{Shell}
# e.g to copy a directory from source to destination
sbatch -p general -q general --mem=2G -c 1 -o movestatus.out --wrap "cp -a source destination"

# it can be used in regular analysis and support multiple commands seperated by ";" (e.g indexing a bam file)
sbatch -p general \
       -q general \
       --mem=10G \
       -c 1 \
       -o samtoolsIndex.out \
       -J bamINdex \
       --wrap "module load samtools/1.9; samtools index INPUTBAMFILE.bam"

# -o outfile ( to collect stderr and stdout sepereately use -o, -e flags)
# -J JOBNAME
```
**CONS:**  There will be no record of the command that is executed, once the job finishes

## How to customize your bash prompt

The prompt is where you enter commands in BASH. 

By default it will probably look like this:

![image](images/plain_prompt.jpg)

But you can change it to suit your needs, or just for fun. For example, this prompt has the format `[ username@hostname ] ~ [ current working directory ]`

![image](images/prompt_2.jpg)