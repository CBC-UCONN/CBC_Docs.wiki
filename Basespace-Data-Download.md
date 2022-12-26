# Download Illumina Data from Basespace

Majority of NGS sequencing facilities provide Illumina sequencing data to clients using Illumina's cloud service [Basespace](https://login.illumina.com/platform-services-manager/?rURL=https://basespace.illumina.com&clientId=basespace&clientVars=aHR0cHM6Ly9iYXNlc3BhY2UuaWxsdW1pbmEuY29tL2Rhc2hib2FyZA&redirectMethod=GET#/). Transfer data from Basespace to Xanadu with the following steps:

### Transfer data from sequencing facility to clients basespace account:

1.  Create an account on basespace (free service) and provide account details (email associated with basespace account) to sequencing facility.

2.  Sequencing facility shares data or transfers the ownership using the your e-mail associated with the basespace account (you will get an e-mail notification).

3.  Log in to basespace account, accept ownership of data, and data is transferred to your account.

### Download Data from a User Basespace Account

Data may be downloaded at command line interface (be sure to use an interactive session) or with a script.

1.  (Executed on [Basespace](https://basespace.illumina.com/home/index) website) Log in to your [Basespace](https://basespace.illumina.com/home/index) account and find the data related to your project. Select Project and then Samples to see available data sets.

2.  Log in to Xanadu cluster using your CAM credentials and start an interactive session using the srun command

    ```srun --pty -p general --qos=general --mem=2G bash```

3.  Create the following two directories in the directory where you would like to copy the data from basespace. If destination is not home, replace `~` with `/path/to/directory`

    ```$ mkdir basespace   #(you will be able to see contents of your basespace account in this directory)```

    ```$ mkdir dinosaur    #(replace dinosaur with your project name)```

4.  Check available modules with `module avail` and look for basemount. Load the most recent basemount module:

    ```$ module load basemount/0.13.3.1573```

5.  Change permissions to allow mount and unmount of basespace directory:

    ```$ chmod 777 ~```

    ```$ basemount basespace```

It will give the following output:
![Selection_074-768x495](https://user-images.githubusercontent.com/78560633/209580914-11263369-20cb-42b5-a872-c54622b99124.png)

6.  Copy the URL from your output shown in the example in the red box and paste in browser. (Do not copy from the above example, copy from your output)! This will open up the Basespace login window. Log in using your credentials and that will authenticate the connection. It may not ask for authentication in future sessions. 

7.  Your datasets (fast.gz files) are not available in 
    `basespace/Projects/$PROJECT_NAME/Samples/$SAMPLE_NAME/Files/`

9.  Next copy fastq.gz files from the $PROJECT_NAME directory to local directory. In this example we have named our $PROJECT_NAME dinosaur:

    ```$ cd basespace/Projects/dinosaur/Samples/
    $ sample_list=$(ls)
    $ for each in $sample_list
    > do
    > mkdir ~/dinosaur/$each
    > cp $each/Files/*.fastq* ~/dinosaur/$each/
    > done
    $ cd ~

```
Once this has finished running, check to ensure transfer.

10.   Next unmount the directory. Use the following code if you are downloading in home directory:

    ```$ basemount --unmount basespace```

    ```$ chmod 700 ~```

If you are not in your home directory simply execute:

    ```$ basemount --unmount basespace```

### Script Example

If you want to download your data with a script, here is an example for the Xanadu cluster: 

In the directory you are trying to download data in:

    ```$ nano basespace_download.sh```

Use the following script as an outline to put in the text editor:

    ```
    #!/bin/bash
    # Submission script for Xanadu
    #SBATCH --job-name=Basespace_dwnld
    #SBATCH --mail-user=first.last@uconn.edu
    #SBATCH --mail-type=ALL
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=1


    module load basemount/0.13.3.1573
    PROJECT_NAME=
    mkdir -p basespace
    chmod 777 ~
    mkdir $PROJECT_NAME  
    basemount basespace
    cd basespace/Projects/$PROJECT_NAME/
    sample_list=$(ls)
    for each in $sample_list
    do
       mkdir ~/$PROJECT_NAME/$each
       cp $each/Files/*.fastq* ~/$PROJECT_NAME/$each/
    done
    cd ~
    basemount --unmount basespace
    chmod 700 ~

```

Run the script:

    ```$ SBATCH basespace_download.sh```