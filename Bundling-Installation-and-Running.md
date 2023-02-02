**[⯇Previous: Expose Addons Reference](https://github.com/Spatchy/Winside/wiki/Expose-Addons-Reference/) | [Next: Distributing and Sharing⯈](https://github.com/Spatchy/Winside/wiki/Distributing-and-Sharing)**

***

# Winsert Bundling
To create a Winsert you can install or share with others, the source files must be bundled into a format Winside's installer can understand. The current method for bundling is manually creating a zip file from your source files. Make sure to select the source files themselves and not a parent folder and add them to the zip file using the built in Windows `send to > zipped (compressed) folder` or using a third party tool like 7Zip or Winrar. Then, so Winside recognizes the file, change the extension from `.zip` to `.winsert`.

# Installation
Once you have obtained a bundled `.winsert` file, you can install it by dragging it onto the installation panel under general settings in the Winside settings menu. When a Winsert is installed, it is given a unique Winsert ID and installed in the `%appdata%/winside/winserts` folder.

# Running
To run an installed Winsert, you need to know its Winsert ID. Winside can be called to run a Winsert by making a request to the URL `winside://<WINSERT_ID>`. The easiest way to do this is to make a shortcut either on your desktop or in Explorer (Right click > new > shortcut) and when it asks for the location, type `winside://<WINSERT_ID>` and click next. On the next page, give it the name you want and click finish. You can then launch your Winsert whenever Winside is running by using that shortcut.

***

**[⯇Previous: Expose Addons Reference](https://github.com/Spatchy/Winside/wiki/Expose-Addons-Reference/) | [Next: Distributing and Sharing⯈](https://github.com/Spatchy/Winside/wiki/Distributing-and-Sharing)**