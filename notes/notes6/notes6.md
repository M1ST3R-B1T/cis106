# Notes 6

## Commands for creating, copying, moving, and removing files

### MKDIR
* `mkdir` stands for **make directory**.
* It is used to create one or more new directories.
* By default, it will give an error if the directory already exists or if the parent directory does not exist.
* You use this command whenever you want to create a new folder to organize your files in your Linux system.

#### FORMULA/USAGES

- `mkdir` + `option` + `directory(ies) to create`

#### EXAMPLES
- See all the options of the mkdir command:
  - `mkdir --help`
- Create a directory in the current directory:
  - `mkdir projects`
- Create multiple directories at once:
  - `mkdir dir1 dir2 dir3`
- Create a directory inside another directory using a relative path:
  - `mkdir projects/notes`

### TOUCH
* `touch` is used to create new, empty files.
* You use this command whenever you need a quick empty file to work with or when you want to update the "last modified" time of a file.

#### FORMULA/USAGES

- `touch` + `option` + `file(s) to create or update`


#### EXAMPLES
- See all the options of the touch command:
  - `touch --help`
- Create an empty file:
  - `touch notes.txt`
- Create multiple files at once:
  - `touch file1.txt file2.txt file3.txt`
- Create a file inside another directory:
  - `touch projects/todo.txt`


### RM
* `rm` stands for **remove**.
* It is used to delete files.
* **Warning:** there is no trash or undo in the command line. Files removed with `rm` are gone permanently.
* You can use this command whenever you want to delete files/folders you no longer need.

#### FORMULA/USAGES

- `rm` + `option` + `file(s) or directory(ies) to remove`


#### EXAMPLES
- See all the options of the rm command:
  - `rm --help`
- Remove a file:
  - `rm notes.txt`
- Remove multiple files at once:
  - `rm file1.txt file2.txt`
- Ask for confirmation before removing a file:
  - `rm -i notes.txt`
- Remove a directory and everything inside it:
  - `rm -r projects`
- Remove a file and print a message about it:
  - `rm -v notes.txt`


### CP
* `cp` stands for **copy**.
* It is used to copy files and directories from one location to another.
* The original file stays where it is, and a new copy is created at the destination.
* You use this command whenever u want to make a backup or duplicate a file.

#### FORMULA/USAGES

- `cp` + `option` + `source file(s) or directory(ies)` + `destination`


#### EXAMPLES
- See all the options of the cp command:
  - `cp --help`
- Copy a file into another directory:
  - `cp notes.txt ~/Documents/`
- Copy multiple files into a directory:
  - `cp file1.txt file2.txt backups/`
- Copy a file and print a message about it:
  - `cp -v notes.txt backups/`

### MV
* `mv` stands for **move**.
* It is used to move files and directories to a new location, or to **rename** them.
* Unlike `cp`, the original is no longer at the old location after the move.

#### FORMULA/USAGES

- `mv` + `option` + `source file(s) or directory(ies)` + `destination`


#### EXAMPLES
- See all the options of the mv command:
  - `mv --help`
- Rename a file:
  - `mv oldname.txt newname.txt`
- Move a file into another directory:
  - `mv notes.txt ~/Documents/`
- Move multiple files into a directory:
  - `mv file1.txt file2.txt backups/`
- Move a directory and its contents:
  - `mv projects ~/Documents/`
