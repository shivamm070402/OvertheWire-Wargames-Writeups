# Bandit Level 12 → Level 13

## Objective
The password is stored in `data.txt`, which is a hexdump of a file that has been repeatedly compressed. Reconstruct the original file and identify its contents.

## Methodology
1. Create a working directory in `/tmp` because the home directory may not be suitable for temporary file manipulation.
2. Copy the challenge file into the working directory.
3. Reverse the hexdump.
4. Identify the compression format after each extraction.
5. Repeat the appropriate decompression operation until readable text is obtained.

## Commands

Create a temporary working directory and copy the file:
```bash
mkdir -p /tmp/bandit12-work
cp data.txt /tmp/bandit12-work/
cd /tmp/bandit12-work
```

Reverse the hexdump:
```bash
xxd -r data.txt > data
```

Identify the file:
```bash
file data
```

Use the tool indicated by `file` to decompress or extract the data. Common examples:

For gzip:
```bash
mv data data.gz
gzip -d data.gz
```

For bzip2:
```bash
mv data data.bz2
bzip2 -d data.bz2
```

For a POSIX tar archive:
```bash
tar -xf data
```

For other gzip or bzip2 layers, repeat the identification and extraction process. Keep track of filenames as each tool may rename or extract files.

## Explanation
- `/tmp` is commonly used for temporary working files.
- `cp` copies the challenge data so the original remains unchanged.
- `xxd -r` reverses a hexadecimal dump into its binary representation.
- `file` identifies the format of the current data.
- `gzip`, `bzip2`, and `tar` handle different compression or archive formats.

Do not assume the next layer has the same format. Run `file` after every extraction and choose the next tool based on its output.

## Result
After all compression layers have been removed, the final readable text contains the password for `bandit13`.

## What I Learned
- How to reverse a hexdump.
- How to identify binary file formats.
- How to work with gzip, bzip2, and tar.
- How to repeat an analysis-and-extraction workflow through nested files.

## Key Takeaways
File identification should guide each extraction step. A reliable workflow is: inspect with `file`, select the correct tool, extract, and inspect again.
