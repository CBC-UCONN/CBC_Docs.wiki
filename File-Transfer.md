# Data Transfer Guidelines

1.  [Globus File Transfer](#globus-file-transfer): Preferred method, especially for datasets greater than 1GB
2.  [Secure Copy (scp)](#secure-copy-scp): Advisable only if the data file size is less than 1GB
3.  [ncftp Transfer Between Clusters](#ncftp-transfer-between-clusters): Transfer data to Xanadu from an ftps server


## Globus File Transfer: 

### Globus Installation:

1. Go to https://www.globus.org/data-transfer and click "Log In" 

2. Select University of Connecticut (If UConn is not a viable option for you, you may choose another organization or use one of the alternate methods as described of the Globus Login page.)

3. Log in using your NetID and password (or other institutional information)

4. Download Globus Connect Personal to your personal computer

5. Follow the installation prompts and then click "Log In"


### Transfer Files with Globus:

1.  Log in to the Globus web app: https://www.globus.org

2.  Choose your local collection (your local computer will have the name that you assigned it during installation)

3.  Connect to UConn HPC by searching for "UCHC Globus Server" in the open collection box

4.  Select UCHC Globus Server and log in with your CAM credentials

note: your home directory will follow the path `/home/FCAM/< username >` and lab directories can be accessed by following the path `/globus/labs/< lab name >`

5.  Select the appropriate file(s), modify any Transfer & Timer Options (we recommend selecting "preserve source file modification times"), and click start to begin transfer


## Secure Copy (scp)

Note that we have multiple server options now:
- `transfer.cam.uchc.edu`: this will accept password authentication or ssh keys. 
- `transfer.hpc.cam.uchc.edu`: this is actually three load-balanced servers. it will **only** accept ssh key authentication and can only be reached through the CAM VPN. 

### Format and compress the data

1.  If you are compressing data on Xanadu, please start an interactive session:

    ```bash
    srun --pty -p general -q general --mem=3G bash
    ```

2.  Next compress the directory that you want to transfer. In this example our directory is called `data`
    ```bash 
    tar -cvzf data.tar.gz data 
    ```

    Create md5sum string
    ```bash 
    md5sum data.tar.gz 
    ```
### Transferring the files

The general syntax for using scp is `scp [source] [destination]`

1.  To transfer your data (data.tar.gz) from local machine to Xanadu:

    ```bash
    scp path/to/data.tar.gz user@transfer.cam.uchc.edu:<Path/to/Destination>
    ```

2.  You will be prompted to enter your CAM password for the Xanadu cluster.

3.  After transfer check the md5sum of the transferred file at the destination to ensure complete and uncorrupted transfer of the data:
    ```bash
    md5sum data.tar.gz
    ```
    The value or string should match the string generated in step 2.
4.  Decompress the file
    ```bash
    tar -xvzf data.tar.gz
    ```

## ncftp Transfer Between Clusters

1.  Start an interactive session

2.  Use ncftp to transfer the data to Xanadu from a ftps server:

```bash
ncftp ftp://ftp.ncbi.nlm.nih.gov/refseq/release/complete/
ncftp /refseq/release/complete > get complete.1.1.genomic.fna.gz
```