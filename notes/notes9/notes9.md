# Notes 9

## Commands for working with text

### GREP
* `grep` is used for searching for text inside files.
* It prints every line that matches the pattern you give it.
* You can also use it to filter the output of another command.
* You use this command whenever you need to find something in a file without reading the whole thing.

#### FORMULA/USAGES

- `grep` + `option` + `pattern` + `file(s) to search`

#### EXAMPLES
- Find the lines that contain the word root:
  - `grep "root" /etc/passwd`
- Search while ignoring upper and lower case:
  - `grep -i "error" app.log`
- Show the line number of each match:
  - `grep -n "TODO" notes.txt`
- Show the lines that do not start with `#`:
  - `grep -v "^#" /etc/fstab`

### AWK
* `awk` is a scripting language used for processing text.
* It splits each line into fields, which are separated by spaces or tabs by default.
* `$1` is the first field, `$NF` is the last field, and `$0` is the whole line.
* You use this command whenever you only need certain columns from a file.

#### FORMULA/USAGES

- `awk` + `option` + `'pattern {action}'` + `file`

#### EXAMPLES
- Print the first field of a file:
  - `awk '{print $1}' inventory.txt`
- Use `:` as the separator and print the group name and ID:
  - `awk -F: '{print $1, $3}' /etc/group`
- Print the names with a score over 50:
  - `awk -F, '$2 > 50 {print $1}' scores.csv`
- Number the first 5 lines of a file:
  - `awk 'NR<=5 {print NR, $0}' notes.txt`

### SED
* `sed` stands for **stream editor**.
* It changes text as it passes through, for example by replacing or deleting it.
* It does not change the original file unless you use `-i`.
* You use this command whenever you need to make the same edit on many lines.

#### FORMULA/USAGES

- `sed` + `option` + `'command'` + `file`

#### EXAMPLES
- Replace the first match on each line:
  - `sed 's/cat/dog/' pets.txt`
- Replace every match:
  - `sed 's/cat/dog/g' pets.txt`
- Delete the first line:
  - `sed '1d' data.csv`
- Print only lines 2 to 4:
  - `sed -n '2,4p' notes.txt`

## How do I use the pipe to redirect the output of a command to another?
The **pipe**, written as `|`, sends the output of one command to the input of the next one. The formula is `command1 | command2`.

- Count the entries in `/etc`:
  - `ls /etc | wc -l`
- Find past apt commands:
  - `history | grep "apt"`
- Sort files and folders by size:
  - `du -sh * | sort -h`

## How do I save the output of a command to a file?
Use `>` to save output to a file. It creates the file if it does not exist, and **overwrites** it if it does. The formula is `command > file`.

- Save the date:
  - `date > today.txt`
- Save a long list of a directory:
  - `ls -l /var/log > logs.txt`
- Save the disk usage:
  - `df -h > disk_report.txt`

## How do I append the output of a command to a file?
Use `>>` to add output to the end of a file without erasing what is already there. The formula is `command >> file`.

- Add a message to a journal:
  - `echo "Backup finished" >> journal.txt`
- Add the date to the same journal:
  - `date >> journal.txt`
- Add memory usage to a report:
  - `free -h >> disk_report.txt`