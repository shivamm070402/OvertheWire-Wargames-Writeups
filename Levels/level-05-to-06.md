# Bandit Level 5 → Level 6

## Objective
Find the file somewhere under the `inhere` directory that:
- Is human-readable.
- Has a size of 1,033 bytes.
- Is not executable.

## Methodology
Use `find` to filter files by type, size, and executable status. Then inspect the matching file.

## Commands
```bash
cd inhere
find . -type f -size 1033c ! -executable
```

Read the matching file:
```bash
cat ./<matching-file>
```

Optional additional inspection:
```bash
file ./<matching-file>
ls -l ./<matching-file>
```

## Explanation
- `find .` searches recursively from the current directory.
- `-type f` selects regular files.
- `-size 1033c` selects files exactly 1,033 bytes in size (`c` means bytes).
- `! -executable` excludes files that are executable by the current user.
- `file` identifies the file type, while `ls -l` displays permissions and size.

## Result
The matching human-readable file contains the password for `bandit6`.

## What I Learned
- How to combine multiple predicates in `find`.
- How to filter by exact file size.
- How to test executable permissions.

## Key Takeaways
`find` is useful for searching large directory trees using precise conditions. Combining filters makes enumeration faster and more accurate.
