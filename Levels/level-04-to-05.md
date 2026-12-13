# Bandit Level 4 → Level 5

## Objective
Find the only human-readable file in the `inhere` directory. The other files are different file types or contain non-readable data.

## Methodology
1. Enter the `inhere` directory.
2. Inspect the files with the `file` command.
3. Identify the file reported as ASCII text or another human-readable text format.
4. Read that file.

## Commands
```bash
cd inhere
ls -la
file ./*
cat ./<identified-text-file>
```

## Explanation
- `file` examines file content and metadata to identify a file type.
- `./*` expands to the entries in the current directory, including ordinary non-hidden filenames.
- `cat` displays the contents of the identified text file.

## Result
The human-readable file contains the password for `bandit5`.

## What I Learned
- File extensions are not a reliable way to identify file types.
- The `file` utility can inspect content signatures and identify formats.
- Shell wildcards can pass multiple paths to a command.

## Key Takeaways
Use file identification tools during enumeration instead of relying only on filenames or extensions.
