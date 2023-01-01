# Image2ANS
## How to install
### Basic method
* Download, drag and drop the install script, and wait a moment for Autodesk Maya to install the required scripts.
* You are ready to use the script!

### Hard way
* Open the drag-and-drop installer in prefered notepad software
* Scroll down to the bottom and locate the try and except checking for imports.
* Using Mayapy in the Autodesk maya Bin folder, install the required scripts.
* While waiting... Download the startup and base ANS script, Drop the base ANS script in base Documents maya scripts folder and make a button for the Maya button with ANS startup script code.

You should be done.

## How to use
* You should see this ui.

![image](https://user-images.githubusercontent.com/20019071/210185425-0c88e5fb-ab6e-48a8-a845-73acda170696.png)

* If you wanna handle multiple files enable the multiple checkbox on the left.
* Click the folder button on the right-hand side...
* Select the **_MINECRAFT TEXTURE_** you wanna auto extrude.

### Image settings
* Alpha threshold lets you choose the max alpha amount before it gets removed and ignored

### Extrusion settings
* Extrude mesh, gives you the option to extrude the mesh or not, if disabled it will just give you a uv'ed plane
* Uv only edges, It rus the Mc Uv fix for only edges of the mesh, this fix is only good for maya.
* Extrude size, How big you want the extrude to be in Maya units.

### Extra features
* Bevel mesh, Bevels the entire extruded mesh
* Optimize mesh, using maya basic optimize feature it'll remove as much as it can.
* Delete history, It'll delete extra history when its done, leaving you with a ready mesh.
* Reconnect vertex, Please don't use, it breaks the mesh, only if you know what you want.
