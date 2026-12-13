# Bandit Level 0 → Level 1

## Objective
Log in to the Bandit server using SSH and read the `readme` file in the home directory to obtain the password for `bandit1`.

## Connection
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```
When prompted, use the starting password supplied by the official Bandit instructions.

## Methodology
1. Connect to the server using SSH.
2. Confirm the current directory and inspect its contents.
3. Read the `readme` file.

## Commands
```bash
pwd
ls -la
cat readme
```

## Explanation
- `ssh` establishes a secure remote shell connection.
- `pwd` prints the current working directory.
- `ls -la` lists files, including hidden files, with details.
- `cat readme` prints the contents of the file.

## Result
The contents of `readme` provide the credential needed for the next level. Use it to connect as `bandit1`.

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

## What I Learned
- How to connect to a remote Linux host over SSH.
- How to navigate and inspect a home directory.
- How to read a text file from the terminal.

## Key Takeaways
SSH is a standard way to access remote Linux systems securely. Basic commands such as `pwd`, `ls`, and `cat` are essential for command-line enumeration.

> Do not publish passwords or other credentials in public writeups.
