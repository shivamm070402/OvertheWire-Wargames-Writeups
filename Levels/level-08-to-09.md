# Bandit Level 8 → Level 9

## Objective
Find the only line in `data.txt` that occurs exactly once. All other lines are repeated.

## Methodology
Sort the file first, then use `uniq` to display lines that occur only once.

## Commands
```bash
sort data.txt | uniq -u
```

## Explanation
- `sort data.txt` places identical lines next to each other.
- The pipe (`|`) sends the output of `sort` to `uniq`.
- `uniq -u` prints only lines that are not repeated in the sorted input.

`uniq` detects adjacent duplicates, which is why sorting first is important.

## Result
The unique line contains the password for `bandit9`.

## What I Learned
- How to combine commands with pipes.
- Why sorting is important before using `uniq`.
- How to filter unique lines from text data.

## Key Takeaways
Pipes let you build small command-line processing workflows by connecting the output of one command to the input of another.
