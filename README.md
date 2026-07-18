# HellCatVault

I built HellCatVault for myself because I do not trust random password-manager products.

Most tools want cloud sync, browser extensions, recovery accounts, telemetry, or some "smart" feature that makes the attack surface bigger. I only need something simple: one portable folder, one vault file, and one master key that I can remember.

HellCatVault is designed for my own external drive workflow:

- keep `HellCatVault.exe` and `vault.hcv` in the same folder
- copy the folder to any Windows machine when needed
- enter my master key
- view the passwords I saved for private files
- close it and leave no cloud account behind

This project is not meant to be pretty. It is meant to be mine.

## Files

```text
HellCatVault.exe   portable vault viewer
vault.hcv          encrypted vault database
vault.meta         small metadata file
README.md          notes for myself
```

## Why I Made This

I do not want my private file passwords stored in browsers, notes apps, cloud drives, or password managers that someone else controls.

For important files, I prefer this model:

```text
external drive password -> opens the drive
HellCatVault master key -> opens the saved passwords
document password       -> opens the protected file
```

Three locks are better than one, especially when each lock uses a different rule.

## My Master Key Policy

I need master keys that are easy for me to remember but annoying for other people to guess.

For HellCatVault, my master key format is:

```text
<reverse_name>_<reverse_name><random_2digit><random_2symbol>
```

Rules:

- `reverse_name` is my chosen name written backward with the original capitalization preserved.
- Use the same reversed name twice.
- Put `_` between the two reversed names.
- Add exactly two digits.
- Add exactly two symbols.
- Do not add spaces.

Example:

```text
name: Thida
master key: adihT_adihT12#$
```
