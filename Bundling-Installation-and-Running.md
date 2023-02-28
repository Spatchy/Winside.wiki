**[⯇Previous: Expose Addons Reference](https://github.com/Spatchy/Winside/wiki/Expose-Addons-Reference/) | [Next: Distributing and Sharing⯈](https://github.com/Spatchy/Winside/wiki/Distributing-and-Sharing)**

***

# Winsert Bundling
To create a Winsert you can install or share with others, the source files must be bundled into a format Winside's installer can understand. Winside version 2023.02 introduced a bundler tool under the Developer tab of the settings menu that can automatically bundle the contents of a folder into a `.winsert` file. The only requirement is that the folder contains a `manifest.json` file.
> **Note:** If you do not see the Developer tab, it must be enabled by selecting "enable developer options" on the general tab

<img width="612" alt="image" src="https://user-images.githubusercontent.com/17989046/221983317-8994d112-64eb-4b89-878e-c64727feac19.png">


# Installation
Once you have obtained a bundled `.winsert` file, you can install it by dragging it onto the installation panel under general settings in the Winside settings menu. When a Winsert is installed, it is given a unique Winsert ID and installed in the `%appdata%/winside/winserts` folder.

# Running
The easiest way to run a Winsert is to create a shortcut to it. As of Winside 2023.02, this can be done automatically on installation by enabling the "create desktop shortcuts" and "create start menu shortcuts" options on the General tab in the settings window. If you wish to save a shortcut to a custom location, you can use the export shortcut button (<img width="15" alt="image" src="https://user-images.githubusercontent.com/17989046/221994670-465c6451-fc2c-468b-bbd6-25008000ad83.png">) under the Winsert's listing in the Winserts tab.

<img width="611" alt="image" src="https://user-images.githubusercontent.com/17989046/221995668-afb85b18-1c07-44d5-9279-712e4c106f3d.png">

***

**[⯇Previous: Expose Addons Reference](https://github.com/Spatchy/Winside/wiki/Expose-Addons-Reference/) | [Next: Distributing and Sharing⯈](https://github.com/Spatchy/Winside/wiki/Distributing-and-Sharing)**

***

<details>
<summary><h6>Previous Versions of This Page</h6></summary>

[2023.01](https://github.com/Spatchy/Winside/wiki/Bundling-Installation-and-Running/0535df2ad38bdd0c9081ceba596ecb5ca07272cc)
</details>