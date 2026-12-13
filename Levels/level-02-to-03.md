# Bandit Level 2 → Level 3

## Objective
Read a file named `--spaces in this filename--` in the home directory.

## Methodology
1. List the files in the current directory.
2. Pass the filename as a single argument by quoting it or escaping its spaces.
3. Read the file.

## Commands
```bash
ls -la
cat "spaces in this filename"
```

For the exact challenge filename:
```bash
cat "spaces in this filename"
```
If the filename begins and ends with two hyphens, include those hyphens inside the quotes:
```bash
cat "--spaces in this filename--"
```

Alternative using escaping:
```bash
cat spaces\ in\ this\ filename
```

## Explanation
- Quotes keep a filename containing spaces together as one argument.
- A backslash (`\`) escapes each space so the shell does not split the filename into multiple arguments.
- `cat` displays the file contents.

## Result
The file contains the password for `bandit3`.

## What I Learned
- How the shell separates command arguments.
- How to work with filenames containing spaces.
- How quoting and escaping affect shell parsing.

## Key Takeaways
Quote filenames with spaces to pass them safely as one argument. Always copy the exact filename shown by `ls`.
