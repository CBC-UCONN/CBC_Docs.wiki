# Download Illumina Data from Basespace

Majority of NGS sequencing facilities provide Illumina sequencing data to clients using Illumina's cloud service [Basespace](https://login.illumina.com/platform-services-manager/?rURL=https://basespace.illumina.com&clientId=basespace&clientVars=aHR0cHM6Ly9iYXNlc3BhY2UuaWxsdW1pbmEuY29tL2Rhc2hib2FyZA&redirectMethod=GET#/). Transfer data from Basespace to Xanadu with the following steps:

### Transfer data from sequencing facility to basespace account:

1.  Create an account on basespace (free service) and provide account details (email associated with basespace account) to sequencing facility.

2.  Sequencing facility shares data or transfers the ownership using the your e-mail associated with the basespace account (you will get an e-mail notification).

3.  Log in to basespace account, accept ownership of data, and data is transferred to your account.

### Download Data from a User Basespace Account

Data may be downloaded at command line interface (be sure to use an interactive session) or with a script.

1.  (Executed on [Basespace](https://basespace.illumina.com/home/index) website) Log in to your [Basespace](https://basespace.illumina.com/home/index) account and find the data related to your project. Select Project and then Samples to see available data sets.

2.  Log in to Xanadu cluster using your CAM credentials and start an interactive session using the srun command

    ```bash
    srun --pty -p general --qos=general --mem=2G bash
    ```

3.  Create the following two directories in the directory where you would like to copy the data from basespace. The best way would be to download data in `/scratch` and then move the data to the location of your choice (/path/to/dataFinalLocation/).

    ```bash 
    # Create a main data directory (preferably by your userid, e.g. here we are using jurassic)
    mkdir -p /scratch/jurassic
    
    # navigate inside the directory
    cd /scratch/jurassic

    mkdir basespace   #(you will be able to see contents of your basespace account in this directory after mounting (4))

    mkdir -p /path/to/dataFinalLocation/dinosaur    #(replace it with your project name and  path for the final location of your data)
    ```

4.  Check available modules with `module avail` and look for basemount. Load the most recent basemount module:

    ```
    module load basemount/0.13.3.1573
    ```

5.   Mount basespace directory:

    ```
    basemount basespace
    ```

It will give the following output:


![Selection_074-768x495](https://user-images.githubusercontent.com/78560633/209580914-11263369-20cb-42b5-a872-c54622b99124.png)


6.  Copy the URL from your output shown in the example in the red box and paste in browser. (Do not copy from the above example, copy from your output)! This will open up the Basespace login window. Log in using your credentials and that will authenticate the connection. It may not ask for authentication in future sessions. 

7.  Your datasets (fast.gz files) are now available in `basespace/Projects/$PROJECT_NAME/Samples/$SAMPLE_NAME/Files/` (most likely).


8.  Copy fastq.gz files from the `$PROJECT_NAME` directory to local directory. In this example `$PROJECT_NAME` is `dinosaur`:

    ```bash
    cd basespace/Projects/${PROJECT_NAME}/Samples/
    sample_list=$(ls)
    for each in $sample_list
    > do
    > mkdir /path/to/dataFinalLocation/dinosaur/$each
    > cp $each/Files/*.fastq* /path/to/dataFinalLocation/dinosaur/$each/
    > done
    cd /scratch/jurassic
    ```
Once this is completed, check to ensure transfer.

9.  Unmount basespace:
    
    ```bash
    basemount --unmount basespace
    
    ```
10. Remove your directory in scratch.
   
   ```
      rm -r /scratch/jurassic
   ```
    
### Download Data with a Script

Use a text editor:

```
nano basespace_download.sh
```

Then modify the following code to use as your own script:

```bash
#!/bin/bash
#SBATCH --job-name=Basespace_download
#SBATCH --mail-user=first.last@uconn.edu
#SBATCH --mail-type=ALL
#SBATCH -n 1
#SBATCH -c 1
#SBATCH --partition=general
#SBATCH --qos=general
#SBATCH -o %x_%j.out
#SBATCH -e %x_%j.err

module load basemount/0.13.3.1573

mkdir /scratch/jurassic
cd /scratch/jurassic

PROJECT_NAME=$<your project name>. # provided by sequencing facility

mkdir -p /path/to/dataFinalLocation/${PROJECT_NAME}

mkdir -p basespace

basemount basespace
cd basespace/Projects/${PROJECT_NAME}/
sample_list=$(ls)
for each in $sample_list
do
    mkdir /path/to/dataFinalLocation/${PROJECT_NAME}/$each
    cp $each/Files/*.fastq* /path/to/dataFinalLocation/${PROJECT_NAME}/$each/
done

cd /scratch/jurassic
basemount --unmount basespace
cd ..
rm -r /scratch/jurassic
```

Run the script in the directory you would like the files copied to:

```bash
SBATCH basespace_download.sh
```
