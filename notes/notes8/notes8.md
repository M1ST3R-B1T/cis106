# Notes 8

## Commands for handling text files

### CAT
* `cat` stands for **concatenate**.
* It reads one or more files and prints their contents to the screen (standard output).
* It can also join several files together into one.
* You use this command whenever you want to quickly "see everything" inside a small text file.

#### FORMULA/USAGES

- `cat` + `option` + `file(s) to display`

#### EXAMPLES
- Display a file:
  - `cat file.txt`
- Display a file with line numbers:
  - `cat -n file.txt`
- Display several files one after another:
  - `cat file1.txt file2.txt`
- Join two files into a new file:
  - `cat file1.txt file2.txt > combined.txt`
- Show a `$` at the end of every line:
  - `cat -E file.txt`

### TAC
* `tac` is `cat` spelled backwards.
* It prints the lines of a file in **reverse order**, starting with the last line.
* You use this command whenever you want to read a file from the bottom up, for example a log file where the newest entries are at the end.

#### FORMULA/USAGES

- `tac` + `option` + `file(s) to display`

#### EXAMPLES
- Print a file in reverse order:
  - `tac file.txt`
- Reverse the output of another command using a pipe:
  - `seq 1 5 | tac`
- Print several files in reverse order:
  - `tac file1.txt file2.txt`

### HEAD
* `head` prints the **first part** of a file.
* By default it shows the first **10 lines**.
* You use this command whenever you only need to "peek" at the beginning of a large file.

#### FORMULA/USAGES

- `head` + `option` + `file(s) to display`

#### EXAMPLES
- Show the first 10 lines of a file:
  - `head file.txt`
- Show the first 5 lines:
  - `head -n 5 file.txt`
- Show everything except the last 3 lines:
  - `head -n -3 file.txt`
- Show the first 20 bytes:
  - `head -c 20 file.txt`
- Show only the first 5 lines of another command's output:
  - `ls -l /etc | head -n 5`

### TAIL
* `tail` prints the **last part** of a file.
* By default it shows the last **10 lines**.
* With the `-f` option it **follows** the file and prints new lines as they are added. Press `Ctrl+C` to stop.
* You use this command whenever you need to see the end of a file, or to watch a log file grow.

#### FORMULA/USAGES

- `tail` + `option` + `file(s) to display`

#### EXAMPLES
- Show the last 10 lines of a file:
  - `tail file.txt`
- Show the last 5 lines:
  - `tail -n 5 file.txt`
- Show everything starting at line 4:
  - `tail -n +4 file.txt`
- Follow a file as new lines are added:
  - `tail -f file.txt`
- Show lines 5 through 7 by combining `head` and `tail`:
  - `head -n 7 file.txt | tail -n 3`

### CUT
* `cut` extracts **selected sections** from each line of a file.
* You can select by **field** (`-f`), by **character** (`-c`), or by **byte** (`-b`). One of these options is required.
* The `-d` option sets the field delimiter. The default delimiter is a **tab**.
* You use this command whenever you want to pull specific columns out of structured text, like `/etc/passwd` or a CSV file.

#### FORMULA/USAGES

- `cut` + `-d delimiter` + `-f fields` + `file(s) to process`
- `cut` + `-c positions` + `file(s) to process`

#### EXAMPLES
- Show the first field (the usernames) of `/etc/passwd`:
  - `cut -d ':' -f 1 /etc/passwd`
- Show the first and third fields:
  - `cut -d ':' -f 1,3 /etc/passwd`
- Show fields 1 through 3:
  - `cut -d ':' -f 1-3 /etc/passwd`
- Show the second column of a CSV file:
  - `cut -d ',' -f 2 data.csv`
- Show the first 5 characters of each line:
  - `cut -c 1-5 file.txt`
- Show every field except the second:
  - `cut -d ':' -f 2 --complement /etc/passwd`

### SORT
* `sort` sorts the **lines** of a file and prints the result.
* By default it sorts alphabetically.
* It does **not** change the original file. It only changes what is displayed.
* You use this command whenever you want to put a list in order or remove duplicate lines.

#### FORMULA/USAGES

- `sort` + `option` + `file(s) to sort`

#### EXAMPLES
- Sort a file alphabetically:
  - `sort file.txt`
- Sort in reverse order:
  - `sort -r file.txt`
- Sort numerically. Without `-n`, `100` would come before `2` because numbers are sorted as text:
  - `sort -n numbers.txt`
- Sort and remove duplicate lines:
  - `sort -u file.txt`
- Sort `/etc/passwd` numerically by its third field (the user ID):
  - `sort -t ':' -k 3 -n /etc/passwd`
- Save the sorted output to a new file:
  - `sort file.txt -o sorted.txt`

### WC
* `wc` stands for