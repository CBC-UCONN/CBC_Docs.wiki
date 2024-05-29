# Welcome to the Mantis Cluster

The UCHC HPC team is excited to introduce the Mantis cluster, our latest high-performance computing resource. As we continue to enhance and optimize its capabilities, we invite our users to explore its features and functionalities during this beta stage. The Mantis cluster is designed to address and overcome limitations related to the older CentOS operating system, SLURM, and other issues previously encountered on the Xanadu cluster.

**Note:** Mantis employs SLURM for its resource management and job scheduling. Currently, the resource headers that are utilized in scripts on Xanadu are compatible and can be used directly on Mantis.  

## How to Access Mantis

### Requesting Access

Access to Mantis is restricted to authorized users. To request an account, please send an email to [cbcsupport@helpspotmail.com](mailto:cbcsupport@helpspotmail.com) with your details and any specific computing needs.

### Connecting to Mantis

Once your account is activated, you can connect to the Mantis cluster using the following SSH command. Please ensure you are connected to the CAM VPN for access:

```
ssh <USERID>@mantis-submit.cam.uchc.edu
```

## Software and Environment Setup

### Available Software

Mantis currently hosts a selection of the software and modules available on Xanadu. Due to differences in operating environments, not all software compiled on Xanadu may be compatible with Mantis. Users are encouraged to verify and, if necessary, recompile or install required software versions.
### Conda/R/Python Environments

Users relying on specific environments from Xanadu may need to recreate these environments on Mantis. This ensures compatibility and optimal performance of applications and scripts.  

**Note** Mantis uses SLURM for resource management and job scheduling.  At present, the resource header in the scripts used on Xanadu can be used on Mantis.  

## Data Management
### File System

Mantis shares its file system with Xanadu, allowing users to access and manage their data seamlessly across both clusters. Users will find their data in the same locations as on Xanadu, simplifying the transition to using Mantis.

## Support and Feedback

As Mantis is still in its beta stage, we welcome your feedback and reports on any issues or requirements to enhance the system. Our support team is here to assist you in adapting to the new cluster and to ensure a smooth computing experience.

For further assistance or to report any issues, please contact [cbcsupport@helpspotmail.com](mailto:cbcsupport@helpspotmail.com).

