# Building
This is page about building script for your own system, or enabling some things that i disabled

## Building mc-pc-ac.py Script with PyInstaller

In order to build mc-pc-ac.py script into a standalone executable, we can use the PyInstaller library. PyInstaller is a tool that converts Python scripts into standalone executables, under Windows, Linux, Mac OS X, FreeBSD, Solaris and AIX.

| Here are the steps to build mc-pc-ac.py with PyInstaller:

Install PyInstaller using pip:
```lua
pip install pyinstaller
```

Navigate to the directory containing mc-pc-ac.py script in the terminal/command prompt.

Run the following command to build the executable:

```lua
pyinstaller mc-pc-ac.py
```

`Note: Some OS/Linux distros will not like to run scripts from local bin, to fix this, you can run this -> ~/.local/bin/pyinstaller mc-pc-ac.py`

PyInstaller will now build the executable, and you will see output in the terminal/command prompt indicating the success of the build.

The standalone executable file mc-pc-ac.py can now be found in the dist directory.

`Note: You can use the --onefile option to create a single file executable, or you can omit it to create a directory containing all the necessary files`