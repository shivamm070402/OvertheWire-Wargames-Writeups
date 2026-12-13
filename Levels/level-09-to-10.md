# Bandit Level 9 → Level 10

## Objective
Find the password in `data.txt`. It is stored among a few human-readable strings and is preceded by several `=` characters.

## Methodology
Extract printable strings from the data file and filter the output for the expected marker.

## Commands
```bash
strings data.txt | grep "==="
```

## Explanation
- `strings data.txt` extracts sequences of printable characters from a file.
- The pipe sends those strings to `grep`.
- `grep "==="` displays lines containing the marker described in the challenge.

## Result
Inspect the matching output to identify the password for `bandit10`.

## What I Learned
- How to extract readable text from binary or mixed-content files.
- How to combine `strings` and `grep`.
- How challenge clues can guide a focused search.

## Key Takeaways
When a file contains binary data mixed with text, `strings` can reveal readable fragments that ordinary `cat` output may not show clearly.
