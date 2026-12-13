# Bandit Level 10 → Level 11

## Objective
Decode the content of `data.txt`, which contains Base64-encoded data, to obtain the password for the next level.

## Methodology
Use the Base64 decoder and inspect the decoded output.

## Commands
```bash
cat data.txt
base64 -d data.txt
```

You can also save the decoded output to a file:
```bash
base64 -d data.txt > decoded.txt
cat decoded.txt
```

## Explanation
- Base64 represents binary data using a text-safe character set.
- `base64 -d` decodes Base64 input.
- `>` redirects command output into a file, replacing its contents if it already exists.

Base64 is an encoding scheme, not encryption. It does not provide confidentiality.

## Result
The decoded text contains the password for `bandit11`.

## What I Learned
- The difference between encoding and encryption.
- How to decode Base64 from the Linux terminal.
- How to redirect command output into a file.

## Key Takeaways
Encoding changes how data is represented; it does not make the data secret. Never treat Base64 as a security mechanism.
