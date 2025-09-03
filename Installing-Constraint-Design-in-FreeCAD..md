# What are the requirements for using Constraint Design?
You must use FreeCAD 1.0 or higher for this addon to work properly.
The most recommended version to use with Constraint Design is 1.1dev, which can be found [here](https://github.com/FreeCAD/FreeCAD/releases) (the releases with names that start with "Development Build" and end with a date)

# How do I install this Addon?
There are two main ways to install Constraint Design for use in the FreeCAD platform,
the recommended way is to use the Addon Manager. The other, more difficult, option is to
manually download the code and add it to the Mod folder in the FreeCAD installation
directory

### Installation through the Addon Manager (RECOMMENDED)
Steps:
1. Open FreeCAD
2. in the top menu of the program, select the "Tools" button, which should open a another menu. From there select the "Addon Manager" button, and then you should see a window pop up.
3. After the addon manager finishes its loading, select the search bar at the top-right, and type "Constraint Design". You should then see the option for Constraint Design.
4. Select that option, then press the install button at the top-right of the window.
5. After it finishes, a dialog will appear. Press "Ok" then close the addon manager
6. Restart the program and you are done!

### Manual Installation
Steps:
1. Goto https://github.com/drwho495/constraintdesign-wb
2. Press the "Code" button at the right of the screen, which should cause a pop-up to appear.
3. Press the "Download ZIP" Button.
4. Goto your file explorer, and extract the zip folder.
5. **This step is important**, you need to make sure FreeCAD can recognize the now extracted folder, which should contain Constraint Design. Open this folder, then make sure you can see multiple different files and sub-directories, NOT just one sub-directory. if you DO see one sub-directory, then what you need to do is move the internals of that directory into the root folder (the one that was created when you extract the ZIP file). It should look like DirectoryA->[addon internals, like files named InitGui.py] instead of DirectoryA->DirectoryB->[addon internals].
6. Find the Mod folder on your system. On windows it is usually: C:\Users\username\Appdata\Roaming\FreeCAD, on Linux is is usually /home/username/.local/share/FreeCAD/Mod (for AppImages and native package installation, at least), for MacOS it is usually /Users/myusername/Library/Application Support/FreeCAD/Mod
7. Move the extracted folder into that Mod folder
8. Restart the program and you are done!