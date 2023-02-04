Welcome to the MC-PC-AC wiki!
# About
## mc-pc-ac (Minecraft PC Anti-Cheat)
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
Usage

# Copy code
@click.command()
@click.option("--auto", is_flag=True, help="Automatically checks the whole system (Unstable, doesn't really work)")
@click.option("--files", is_flag=True, help="Will check the whole system drive including .minecraft")
@click.option("--deleted", is_flag=True, help="Checks the trash bin")
@click.option("--minecraft", is_flag=True, help="Deeply check .minecraft folder for files made by cheats")
@click.option("--reg", is_flag=True, help="Check in registry (WINDOWS ONLY)")
@click.option("--logs", is_flag=True, help="Scans logs for any suspicious things")
# Functionalities
The script provides several functionalities:

auto: Automatically checks the whole system.
files: Will check the whole system drive, including the .minecraft folder.
deleted: Checks the trash bin for deleted files made by cheats.
reg: Check the Windows registry (Windows only).
logs: Scans logs for any suspicious activities.
minecraft: Deeply check the .minecraft folder for files made by cheats.