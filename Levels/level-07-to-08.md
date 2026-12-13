# Bandit Level 7 → Level 8

## Objective
Find the password in `data.txt`. It is on the line next to the word `millionth`.

## Methodology
Search the file for the target keyword with `grep`.

## Commands
```bash
grep "millionth" data.txt
```

## Explanation
- `grep` searches input for lines matching a pattern.
- `"millionth"` is the search term.
- `data.txt` is the file being searched.

If the file is large, `grep` is more efficient than manually reading every line.

## Result
The matching line contains the keyword and the password for `bandit8`.

## What I Learned
- How to search text files using a keyword.
- How to use `grep` for targeted content discovery.

## Key Takeaways
Use text-search utilities to locate relevant information in large files instead of reading them line by line.
