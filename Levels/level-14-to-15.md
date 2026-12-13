# Bandit Level 14 → Level 15

## Objective
The password for `bandit15` can be retrieved by submitting the current `bandit14` password to TCP port `30000` on `localhost`.

## Prerequisite
First, make sure you are logged in as `bandit14`:
```bash
whoami
```

The output should identify the current account as `bandit14`.

## Methodology
Connect to port `30000` on localhost with Netcat, then submit the current level's password when prompted.

## Commands

Start a Netcat connection:
```bash
nc localhost 30000
```

Paste the current `bandit14` password into the connection and press Enter. The service responds with the password for `bandit15`.

You can also send the password through a pipe without displaying it in the writeup:
```bash
cat /etc/bandit_pass/bandit14 | nc localhost 30000
```

## Explanation
- `nc` (Netcat) creates a network connection and can send or receive data.
- `localhost` refers to the same machine on which the command is running.
- `30000` is the TCP port used by the challenge service.
- The password is sent as input to the service, which returns the next level's password.
- The pipe (`|`) sends the output of `cat` directly to Netcat.

The password file for `bandit14` is readable only by the appropriate account. If you receive a permission error, check that you are actually logged in as `bandit14`.

## Result
The service returns the password for `bandit15`.

## What I Learned
- How to connect to a local TCP service using Netcat.
- How client and server processes exchange text over a TCP connection.
- How standard output can be piped into a network utility.
- How Linux file permissions control access to password files.

## Key Takeaways
A network service can accept input and return data over a TCP connection. Always verify your current user and understand the service's expected input before troubleshooting.
