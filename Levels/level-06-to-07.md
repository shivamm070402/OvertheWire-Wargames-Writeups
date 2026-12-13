# Bandit Level 6 → Level 7

## Objective
Find a file somewhere on the server with all of these properties:
- Owned by user `bandit7`.
- Owned by group `bandit6`.
- Exactly 33 bytes in size.

## Methodology
Search from the filesystem root and suppress permission errors so the results are easier to inspect.

## Commands
```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

Read the matching file using the path returned by `find`:
```bash
cat <full-path-to-file>
```

## Explanation
- `/` starts the search at the filesystem root.
- `-type f` selects regular files.
- `-user bandit7` filters by owner.
- `-group bandit6` filters by group.
- `-size 33c` selects files exactly 33 bytes long.
- `2>/dev/null` redirects standard error to `/dev/null`, hiding expected permission-denied messages.

## Result
The matching file contains the password for `bandit7`.

## What I Learned
- How Linux represents file ownership and group ownership.
- How to search across a filesystem with `find`.
- How to redirect standard error.

## Key Takeaways
Permission errors during a system-wide search do not necessarily mean the search failed. Redirecting standard error can make useful matches easier to see.
