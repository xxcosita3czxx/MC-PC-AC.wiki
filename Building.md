# Building
This is page about building script for your own system, or enabling some things that i disabled

## Building mc-pc-ac.py with PyInstaller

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

And btw, you should use pre-programed scripts inside build/ directory

## Building mc-pc-ac.py with Nuitka (UNSTABLE)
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

# Enabling disabled functions
Here i will say how to enable some unstable/not really working functions

## option --auto
This will enable the --auto, which i disabled cause it was broken

To enable:

- Just uncomment lines 113 and 114 (1)
- and comment line 112 (2)
```python
        if sel == "Y" or sel == "y" or sel == "Yes" or sel == "yes":
   2.  -->  print("UNSTABLE, USE 'mc-pc-ac --auto' instead")
   1.  -->  # print("Start auto checking...")
   1.  -->  # auto_chck()
        elif sel == "N" or sel == "n" or sel == "No" or sell == "no":
```
Code should look like this:
```python
        if sel == "Y" or sel == "y" or sel == "Yes" or sel == "yes":
            # print("UNSTABLE, USE 'mc-pc-ac --auto' instead")
            print("Start auto checking...")
            auto_chck()
        elif sel == "N" or sel == "n" or sel == "No" or sell == "no":
```

It should be now enabled

`Note: Option --auto could be ran, but it will do nothing, cause it needs *CHEAT* variable;`