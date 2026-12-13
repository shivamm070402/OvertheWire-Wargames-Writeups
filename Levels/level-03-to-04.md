# Bandit Level 3 → Level 4

## Objective
Find the password stored in a hidden file inside the `inhere` directory.

## Methodology
1. Enter the `inhere` directory.
2. List all entries, including hidden files.
3. Read the hidden file that contains the password.

## Commands
```bash
ls
cd inhere
ls -la
cat ./<hidden-filename>
```

Replace `<hidden-filename>` with the actual hidden filename discovered in the directory.

## Explanation
- `cd inhere` changes the current directory.
- `ls -la` includes hidden files, whose names generally begin with a dot.
- `cat` prints the contents of the selected file.

## Result
The hidden file contains the password for `bandit4`.

## What I Learned
- Linux hidden files are not shown by a normal `ls` listing.
- The `-a` option displays hidden directory entries.
- The `-l` option displays detailed file information.

## Key Takeaways
When a file appears to be missing, inspect the directory with `ls -la` before assuming it is not present.
