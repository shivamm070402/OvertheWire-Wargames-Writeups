# Bandit Level 13 → Level 14

## Objective
The password for `bandit14` is not provided directly. A private SSH key named `sshkey.private` is available in the `bandit13` home directory. Use the key to authenticate as `bandit14`.

## Methodology
1. Log in as `bandit13`.
2. Inspect the home directory and locate `sshkey.private`.
3. Confirm that it is an SSH private key.
4. Use the key to authenticate as `bandit14` on the Bandit host, using the challenge SSH port.

## Commands
```bash
pwd
ls -la
file sshkey.private
```

Connect to the next account from the Bandit host:
```bash
ssh -i sshkey.private -o IdentitiesOnly=yes bandit14@localhost -p 2220
```

If SSH rejects the key because its permissions are too open, restrict access:
```bash
chmod 600 sshkey.private
```

Then retry the SSH command.

After successful login, verify the account:
```bash
whoami
```

## Explanation
- `file sshkey.private` checks the file type.
- `ssh -i` specifies the private key used for authentication.
- `IdentitiesOnly=yes` tells SSH to use the explicitly supplied identity.
- `-p 2220` selects the Bandit SSH service port.
- `chmod 600` gives the file owner read/write permission and removes access for group and others.

The `localhost` target is used from within the Bandit environment, where the next account's SSH service is reachable.

## Result
Successful key-based authentication opens a session as `bandit14`. The next challenge can then be completed using the `bandit14` account.

## What I Learned
- How SSH public-key authentication works at a practical level.
- How to specify a private key with `ssh -i`.
- Why private key files need restrictive permissions.
- How `localhost` refers to the current machine.

## Key Takeaways
Private keys are credentials. Keep them private, use restrictive file permissions, and never commit private keys or passwords to a public repository.
