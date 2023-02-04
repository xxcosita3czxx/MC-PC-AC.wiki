Welcome to the MC-PC-AC wiki!
# About
- mc-pc-ac (Minecraft PC Anti-Cheat)
A script to check for suspicious files on your PC, specifically related to Minecraft cheating.

# Features
Check the whole system drive, including the .minecraft folder.
Check the trash bin for deleted files made by cheats.
Check the Windows registry (Windows only).
Scan logs for any suspicious activities.

# Dependencies
click
time
os
platform
mcpcacconfig
colorama

# Usage

```lua
Usage: mc-pc-ac [OPTIONS]

Options:
  --auto        Automatically checks the whole system (Unstable, doesn't really work)
  --files       Will check the whole system drive including .minecraft
  --deleted     Checks the trash bin
  --minecraft   Deeply check .minecraft folder for files made by cheats
  --reg         Check in registry (WINDOWS ONLY)
  --logs        Scans logs for any suspicious things
  --help        Show this message and exit.
```

# Functionalities
The script provides several functionalities:

auto: Automatically checks the whole system.

files: Will check the whole system drive, including the .minecraft folder.

deleted: Checks the trash bin for deleted files made by cheats.

reg: Check the Windows registry (Windows only).

logs: Scans logs for any suspicious activities.

minecraft: Deeply check the .minecraft folder for files made by cheats.

# Error codes

## Error 000
- This code means that code exited without error, this should not be acomplished as error
## Error 001
- Compatiility error, this error means that you have some kind of ohio device, or mac os