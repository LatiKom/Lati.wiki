# Welcome to the Lati wiki!
This application has a lot of information and functions and files, I'll tell you about each of them, by the way, I'm your Guide, you can call me that, there will be a lot of information.

# Install Application
We download the project to your desktop, for this you need to take 3 steps, you can also edit the project as you want, because there is an MIT license, but here are the actions themselves:
- Download the .zip file from the GitHub repository to your device and decompress it first.
- Go to the command line and write a simple command `cd "path"`.
- Then download all the necessary modules using the command `pip install -r requirements.txt`

> Also if you get pip error try pip3 same with python/python3. Python must be installed.

After installation, we can move on to setting up the project and debugging it.

# Project setup
Project setup is very easy to learn, there are files that can be changed and also a standard list of built-in packages in the application itself that can be enabled via the `"state": true` variable in the package file, also check for package compatibility.

Each name in the files affects its own function, which can be changed, for example, in the settings file, you can change the location of the elements and also their functions and names, you can also customize the window, in the theme file, you can customize the color palette for yourself and make your own theme.

## Settings
The settings file is not very large, but it can be difficult to understand and configure, there are many elements, some of them are better left untouched, for example: `minimizable`, visualization may fail.
```json
{
    "linebar": true,
        "linebar-widget": {
            "side": "left",
            "fill": "y",
            "expand": false
    }
}
```

## Themes
There are many options for themes, both white classic and dark ones, no one has canceled the user-friendly themes that can be downloaded on the forums or in our channels, you can also write it yourself in the form of a package or customize the file, you can also adjust the colors, which is what the theme does, there many elements also have syntax highlighting, or rather its colors that can be changed for yourself, also fonts that you can add your own or download.
```json
{
    "config": {
        "border": false,
        "custom-styles": true,
        "insert": {
            "insert-color": "#ee6c4d",
            "insert-width": 2
        }
   }
}
```

## Keys
Keyboard shortcuts are a very unpleasant file that I really don’t like and you probably don’t like it either, because there are a lot of incomprehensible things there, one combination is a sheet with 2 elements, 1 element is visual, 2 is a working one that is responsible for key binding, you can change and add, standard keyboard layout is `MacOS` but you can install `Windows` and also: `LinuxOS`, `VS code`, `Vim`, `Kate` the list ends here.
```json
{
    "key.run-module": [
        "Command-R", 
        "<Command-r>"
    ]
}
```

## Run and Debug
The code launch file is the smallest but very important, there are only 2 elements, where 1 element is the automatic search for the python file, 2 element is the global path to the python file.
```json
{
    "auto-interpretator": true,
    "hand-interpretator": "usr/bin/python3"
}
```

## Programm Langs
Setting up the language and adding your own is very difficult, so far there is only 1 language, this is Python, but in our store there are advanced languages ​​​​and packages that can be connected, we don’t hammer this program for only one language, the rest are already plugins and packages, reading syntax uses `regex`.
```json
{
    "INSTANCE": "\\b(?P<INSTANCE>super|self|cls)\\b",
    "COMMENT": "(?P<COMMENT>#[^\\n]*)",
    "SYNC": "(?P<SYNC>\\n)"
}
```