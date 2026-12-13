# Bandit Level 1 → Level 2

## Objective
Find and read a file named `-` in the home directory. The filename is unusual because a leading hyphen is commonly interpreted by commands as an option.

## Methodology
1. Inspect the home directory.
2. Use a path that explicitly identifies the file.
3. Read its contents.

## Commands
```bash
ls -la
cat ./-
```

Alternative:
```bash
cat < -
```

## Explanation
- `ls -la` displays all directory entries, including hidden files.
- `./-` tells the shell and command to interpret `-` as a filename in the current directory.
- `cat` prints the file contents.
- `cat < -` uses shell input redirection to open the file.

## Result
The file content is the password for `bandit2`. Use it to log in to the next level.

## What I Learned
- Filenames can contain characters that have special meaning to command-line tools.
- Prefixing a filename with `./` can prevent it from being treated as an option.

## Key Takeaways
When a filename begins with a hyphen, use an explicit path such as `./filename` or an appropriate option terminator (`--`) where supported.
