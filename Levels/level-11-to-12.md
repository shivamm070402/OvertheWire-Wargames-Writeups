# Bandit Level 11 → Level 12

## Objective
Decode the password in `data.txt`. All alphabetic characters have been rotated by 13 positions (ROT13).

## Methodology
Use `tr` to translate each letter to the letter 13 positions away in the alphabet.

## Commands
```bash
cat data.txt
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## Explanation
- `tr` translates characters from one set to another.
- `A-Za-z` represents uppercase and lowercase English letters.
- `N-ZA-Mn-za-m` maps each letter to its ROT13 counterpart.
- ROT13 is reversible: applying it twice returns the original text.

## Result
The decoded text contains the password for `bandit12`.

## What I Learned
- How substitution ciphers work.
- How to use `tr` for character translation.
- Why ROT13 is obfuscation rather than secure encryption.

## Key Takeaways
Simple substitution methods can be reversed easily and should not be used to protect sensitive information.
