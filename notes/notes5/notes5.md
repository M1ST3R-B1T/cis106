# Notes 5

## Commands for navigating the file system

### LS
* `ls` is used for listing files and directories.
* By default it will list the current directory when no directory is specified.
* Listing means to see what is inside a directory.
* You can  use this command whenever you want to "open and see" what is inside a given folder in my Linux system.
* You can also use this command when u need to see some information (metadata) of a file. For example, when it was last edited, its size, permissions, etc...

#### FORMULA/USAGES

- `ls` + `option` + `directory(ies) or file to list`

#### EXAMPLES
- See all the options of the ls command:
  - `ls --help`
- List the files in the current directory:
  - `ls`
- List all the files including hidden files in current directory:
  - `ls -A`
- Long list a directory
  - `ls -lA ~/Pictures`


### CD
* `cd` stands for **change directory**.
* It moves you from the current working directory to another directory.
* It is a shell built-in, so use `help cd` instead of `man cd` to read about it.
* You use this command whenever you want to "go inside" a folder so that I can work with the files in it.

#### FORMULA/USAGES

- `cd` + `path to directory`

#### EXAMPLES
- Go to your home directory:
  - `cd ~`
- Go to a directory using a relative path:
  - `cd Documents/notes`
- Go up one level to the parent directory:
  - `cd ..`
- Go back to the previous directory:
  - `cd -`

### PWD
* `pwd` stands for **print working directory**.
* It prints the absolute path of the directory you are currently in.
* YOu use this command whenever you get lost and need to know where you are in the file system.

#### FORMULA/USAGES

- `pwd`

#### EXAMPLES
- Print the current working directory:
  - `pwd`
- Move to another directory and print where you are:
  - `cd /home/Downloads/Games` then `pwd`
- Go up one level and print where you are:
  - `cd ..` then `pwd`

## What is a variable?
A **variable** is a named place in memory that stores a value, such as text or a number. The name lets you refer to the value later without retyping it. To create one in Bash, write the name, an equals sign, and the value, with no spaces around the `=`. 
For example: `NAME="Linux"`.

## How do I use a variable?
To use a variable, put a dollar sign `$` in front of its name. Bash replaces it with the stored value.

```console
$ COURSE="CIS 106"
$ echo $COURSE
CIS 106
```

Use `unset COURSE` to remove it.

## What is an environment variable?
An **environment variable** is a variable that is available to the shell and to every program started from that shell. Environment variables hold settings such as who the user is and where to look for commands. Common ones are `HOME` (your home directory), `USER` (your username), `SHELL` (your shell), `PWD` (current directory), and `PATH` (directories searched for commands). Use `printenv` to list them all.

```console
$ echo $HOME
/home/user
```

## What is a user defined variable?
A **user defined variable** is a variable that you create yourself, as opposed to one the system already provides like `HOME`. 

## What is the root directory?
The **root directory**, written as `/`, is the top-level directory of the Linux file system. Every other file and directory is located somewhere beneath it. It is not the same as `/root`, which is the home directory of the root user (the administrator).

## What does “Parent Directory” mean?
The **parent directory** is the directory that directly contains the current directory, one level above it. It is written as `..`. For example, the parent directory of `/home/user/Documents` is `/home/user`, and `cd ..` takes you there.

## What does “Current working directory” mean?
The **current working directory** is the directory you are in at this moment in the terminal. Commands that use relative paths start from here. It is written as `.` and you can display it with `pwd`.

## What is an absolute path? Include an example
An **absolute path** is the full address of a file or directory, starting from the root directory `/`. It works the same no matter where you currently are.

Example: `cd /home/user/cis106/notes`

## What is a relative path? Include an example
A **relative path** describes a location starting from the current working directory. It does not begin with `/`, so the result depends on where you currently are.

Example: if you are in `/home/user`, then `cd Documents/notes` moves you to `/home/user/Documents/notes`. Using `..`, `cd ../Pictures` from `/home/user/Documents` moves you to `/home/user/Pictures`.

## What is the difference between “Your home directory” and “The home directory”?
**Your home directory** is the personal directory of the user who is logged in, where your files and settings are stored. It is stored in the `HOME` variable and can be reached with `~`. For a user named `alice` it is usually `/home/alice`.

**The home directory** is `/home`, the directory that contains the home directories of all regular users (for example `/home/alice` and `/home/bob`).