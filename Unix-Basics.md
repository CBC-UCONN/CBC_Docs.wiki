# Unix/Linux Command Line Basics

* [Basics](#basics)
    *
    *
    *
    *
    *
* [Finding Things]
*

## Basics

### Notes
* Unix/Linux command line is case sensitive
* the hash/pound sign (#) indicates end of a command the start of a comment
* the notation <...> refers to variables and file names that need to be specified by the user. The symbols < and > need to be excluded

### Orientation

#### Viewing and Changing the present working directory
```bash
pwd           # get the full path of the present working directory
ls            # list content of pwd
ls -l         # similar to ls, but provides more information on files and directories
ls -a         # includes hidden files (.name) as well
ls -R         # lists subdirectories recursively
ls -t         # lists files in chronological order
cd <dir_name> # brings you to the indicated directory
cd ~          # brings you to your home directory
cd ..         # moves you one directory up
cd ../..      # moves two directories up (and so on)
cd -          # go back to where you were before the last directory change
```
#### The tilde symbol (~) is the path to your home directory and a period/dot (.) refers to the present working directory. This will happen anywhere on the command line:
```bash
echo ~        # view the complete path of your home (similar to pwd)
find ~        # list all your files (including everything in sub-directories)
ls ~          # list the top level files and directories of your home directory
ls .          # list the files and directories in the directory you are currently in
du -sch ~/*   # calculate the file sizes in your home
```
#### Viewing file information, user, and host:
```bash
stat <file-name> # Last modification time stamps, permissions, and size of a file
hostname         # shows on which machine you are (same as "echo $HOSTNAME")
```

### Files and Directories
```bash
mkdir <dir_name>    # creates specified directory
rmdir <dir_name>    # removes an empty directory
rm <file_name>      # removes file
rm -r <dir_name>    # removes directory including its content, but asks for confirmation, 'f' argument turn confirmation off
cp <name> <path>    # copy file/directory as specified in path (-r to include content in directories)
mv <name1> <name2>  # renames directories or files
mv <name> <path>    # moves file/directory as specified in path
```

### Handy Shortcuts

* Using the up arrow and down arrow will scroll through command history
* `history` shows all commands you have used recently
* The tab key will auto complete a file/directory
* `q` exit out of text file viewing
* control shortcuts in command line
    ```bash
    ctrl+a # cursor to beginning of command line
    ctrl+e # cursor to end of command line
    ctrl+w # cut last word
    ctrl+k # cut from cursor to end of the line
    ctrl+y # paste content that was cut by ctrl+w or ctrl+k
    ```

### Unix Help

```bash
man <something> # general help
man wc          # manual on program 'word count' wc
wc --help       # short help on wc
soap -h         # for less standard programs
```

For more on universally available Linux commands with detailed examples and explanations: http://www.linuxconfig.org/linux-commands

## Finding Things
