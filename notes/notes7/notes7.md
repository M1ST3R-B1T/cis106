# Notes 7

## Wildcards

* **Wildcards** are special characters that the shell expands into a list of matching file and directory names **before** the command runs.
* They let you work with many files at once instead of typing every name.
* Wildcards only match files that **already exist**.
* Wildcards do **not** work inside quotes. For example, `ls "*.txt"` looks for a file literally named `*.txt`.
* Any command that accepts file names can use wildcards, such as `ls`, `cp`, `mv`, and `rm`.


### Asterisk `*` Wildcard

#### DESCRIPTION
* `*` matches **any number of characters**, including no characters at all.

#### EXAMPLES
- List all the files ending in `.txt`:
  - `ls *.txt`
- List all the files that start with `file`:
  - `ls file*`
- Copy all the `.jpg` files into a directory named `backup`:
  - `cp *.jpg backup/`


### Question mark `?` Wildcard

#### DESCRIPTION
* `?` matches **exactly one character**, any character.

#### EXAMPLES
- List files named `file`, then any single character, then `.txt`:
  - `ls file?.txt`
- List all the files with exactly 5 characters before the extension:
  - `ls ?????.txt`
- List all the `.jpg` files whose name is exactly 5 characters long:
  - `ls ?????.jpg`


### Square brackets `[ ]` Wildcard

#### DESCRIPTION
* `[ ]` matches **exactly one character** from the set or range inside the brackets.
* A **range** is written with a dash, such as `[a-c]` or `[0-9]`.
* Putting `!` (or `^`) right after the opening bracket **negates** the set, so it matches any character **not** listed.
* **Character classes** can also be used inside the brackets, such as `[[:digit:]]`, `[[:upper:]]`, and `[[:lower:]]`.

#### EXAMPLES
- List `file1.txt` and `file2.txt` only:
  - `ls file[12].txt`
- List the files whose character after `file` is a letter from `A` to `B`:
  - `ls file[A-B].txt`
- List the files whose character after `file` is **not** a number:
  - `ls file[!0-9].txt`
- List the files whose character after `file` is a digit, using a character class:
  - `ls file[[:digit:]].txt`

---

## Brace Expansion

* **Brace expansion** generates multiple text strings from a pattern written inside curly braces `{ }`.
* Unlike wildcards, it does **not** look at existing files. It simply creates the text, so it can be used to **create** many files and directories at once.
* Items are separated by commas **with no spaces**, or by two dots for a range.
* You can use it with `mkdir -p` to build an entire directory structure with one command.

#### FORMULA/USAGES

- `{item1,item2,item3}` for a list
- `{start..end}` for a sequence of numbers or letters
- `{start..end..step}` for a sequence that skips by a step

#### BASIC EXAMPLES
- Show a list expansion:
  - `echo {a,b,c}`
- Show a number sequence:
  - `echo {1..5}`
- Show a letter sequence:
  - `echo {a..e}`
- Show a sequence with a step of 2:
  - `echo {0..10..2}`
- Add numbers with leading zeros:
  - `echo {01..05}`

### Creating directories examples:

#### EXAMPLE 1: A project folder with three subdirectories

- Create a `project` directory with `src`, `docs`, and `tests` inside:
  - `mkdir -p project/{src,docs,tests}`

```console
$ mkdir -p project/{src,docs,tests}
$ tree project
project
├── docs
├── src
└── tests

4 directories, 0 files
```

#### EXAMPLE 2: Two courses, each with their own subdirectories

- Brace expansion can be used more than once in the same path. The shell combines every possibility:
  - `mkdir -p school/{cis106,math101}/{labs,notes}`

```console
$ mkdir -p school/{cis106,math101}/{labs,notes}
$ tree school
school
├── cis106
│   ├── labs
│   └── notes
└── math101
    ├── labs
    └── notes

7 directories, 0 files
```


#### EXAMPLE 3: Creating files with brace expansion

- Create 5 empty files named `report1.txt` through `report5.txt`:
  - `touch report{1..5}.txt`
- Create a website layout with directories and files in one command:
  - `mkdir -p website/{css,js,images} && touch website/index.html website/css/style.css`

```console
$ touch report{1..5}.txt
$ ls report*
report1.txt  report2.txt  report3.txt  report4.txt  report5.txt
```
