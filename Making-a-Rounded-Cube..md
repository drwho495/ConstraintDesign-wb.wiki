###### Important Note: This tutorial expects you to know the basics of CAD software (like sketches, extrusions, fillets, and etc.)
This guide will show you how to create a rounded cube with this addon.

To start, you need to create a new document.
You can do this in FreeCAD be pressing Ctrl+N or, in the menu, select file -> new document.

Now you need to open the Constraint Design workbench, which can be done by selecting it from the horizontal bar or from the dropdown at the top left of the UI (this depends on how you setup FreeCAD in preferences.)

This is what your toolbar should look like:

<img width="683" height="118" alt="image" src="https://github.com/user-attachments/assets/f1e0f277-f14d-403a-9962-4ca6f601ed8e" />

Now you need to create a container for all of the features in your part (similar to how it works in the native design workbenches of FreeCAD.)
To do this, press the red stair step shaped button (it will not have an arrow in front of it!)

The container should be created in the Tree View (it should be called "PartContainer")

By default, newly created Part Containers will be the "Active Object", which means that it is the part that you are actively editing, and any sketches, extrusions or other features that you create will be put inside of it.

This is what your tree view (otherwise known as the model panel) will look like:

<img width="263" height="466" alt="image" src="https://github.com/user-attachments/assets/7b11ddf0-82ef-4446-8ad4-0cfe0c69da83" />



Now we need to make our first sketch. This can be done by pressing the "Create Sketch" button in the toolbar.

<img width="810" height="132" alt="image" src="https://github.com/user-attachments/assets/93676619-93e6-48ec-b8c5-c5bb1ac54685" />


After pressing this button, a sketch will appear in the newly made Part Container.
There should be a blue checkmark by the container and sketch, you can press Ctrl+R (F5 on some installations) or the refresh button in the toolbar

<img width="454" height="233" alt="image" src="https://github.com/user-attachments/assets/5a5bcd6d-fdd4-4bd7-94e7-9b83a2a24a47" />


To open the sketch, double click it in the tree view. The sketcher workbench should open, and your view should orientate to the top (or XY) plane.
To create the base rectangle of the Part, you can press G then R (not all at once!) on your keyboard, or you can press the rectangle button

<img width="378" height="143" alt="image" src="https://github.com/user-attachments/assets/d76c5b44-e8f2-406e-bae3-798e96dbd99f" />

You can then create a rectangle in the center of the screen
###### Note: It will be created from the corner, unless you use a center rectangle with the G then V keyboard shortcut.
The sketch should look something like this:

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/4121e511-915f-49b1-b533-d502a6e4be4c" />
###### Note: My UI here is slightly modified from the default, as I use dark mode here and I moved the task panel to the right.

Press the "Close" button in the task panel.