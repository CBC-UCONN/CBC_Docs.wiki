# Unix/Linux Command Line Basics

### Notes
* Unix/Linux command line is case sensitive
* the hash/pound sign (#) indicates end of a command the start of a comment
* the notation <...> refers to variables and file names that need to be specified by the user. The symbols < and > need to be excluded

## Basics

### Orientation

#### Viewing and Changing the present working directory
```bash
pwd # get the full path of the present working directory
ls # list content of pwd
ls -l # similar to ls, but provides more information on files and directories
ls -a # includes hidden files (.name) as well
ls -R # lists subdirectories recursively
ls -t # lists files in chronological order
cd <dir_name> # brings you to the indicated directory
cd ~ # brings you to your home directory
cd .. # moves you one directory up
cd ../.. # moves two directories up (and so on)
cd - # go back to where you were before the last directory change
```
#### The tilde symbol (~) is the path to your home directory. This will happen anywhere on the command line:
```bash
echo ~ # view the complete path of your home (similar to pwd)
find ~ # list all your files (including everything in sub-directories)
ls ~ # list the top level files and directories of your home directory
du -sch ~/* # calculate the file sizes in your home
```
#### Viewing file information, user, and host:
```bash
stat <file-name> # Last modification time stamps, permissions, and size of a file
hostname # shows on which machine you are (same as "echo $HOSTNAME")
```

### Files and Directories
```bash
mkdir <dir_name> # creates specified directory
rmdir <dir_name> # removes an empty directory
rm <file_name> # removes file
rm -r <dir_name> # removes directory including its content, but asks for confirmation, 'f' argument turn confirmation off
cp <name> <path> # copy file/directory as specified in path (-r to include content in directories)
mv <name1> <name2> # renames directories or files
mv <name> <path> # moves file/directory as specified in path
```

### Copy and Paste


