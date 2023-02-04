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

## Building mc-pc-ac.py with Nuitka
Nuitka is a Python compiler that converts Python code into an executable standalone binary. The resulting binary is independent of the Python interpreter and can be run on systems without Python installed.

- To convert the mc-pc-ac.py script with Nuitka, follow these steps:

Install Nuitka: You can install Nuitka using pip by running the following command:
```lua
pip install nuitka
```
Compile the script: Run the following command in your terminal/command prompt to compile the mc-pc-ac.py script:
```lua
nuitka --standalone mc-pc-ac.py
```
This will generate a standalone binary file with the same name as the original script, but with a different file extension (.dist).

Run the binary: You can now run the binary on the target system just like you would with any other executable. No Python interpreter is required on the target system.
`Note: Nuitka is not compatible with all Python libraries, maybe it will not work, preffering using pyinstaller or included build script`
