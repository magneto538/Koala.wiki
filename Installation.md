## Pre-requisites

In order to use Koala, you have to fulfill the following requirements: 

* **[Sublime Text 3](http://www.sublimetext.com/3)**. Download and install the latest version.


* **[Latest version of Kontakt FULL](https://www.native-instruments.com/en/products/)**. You simply cannot use Kontakt Player to execute your own Scripts. Full version is needed.


## Configuring Sublime Text

After installing Sublime Text 3 BETA and Kontakt, you need to setup SublimeText in order to be able to compile your KSP scripts.


### Install Package Control

**Package Control** is an extension for Sublime Text 3 which enables the developer to access to a ton of Sublime Text packages. By installing Package Control, you will be able to search the repository and download all the packages you need.

To install Package Control, [please refer to this guide](https://packagecontrol.io/installation).


### Install Sam Windell's fork of SublimeKSP

Now we need to install **[Sam Windell's fork of SublimeKSP](https://github.com/nojanath/SublimeKSP)**. 
SublimeKSP is a package for SublimeText 3 originally made by Nils Liberg. Sam did a great job by improving it. Starting from v2.0.0, **Koala is entirely based on Sam's compiler,** so you have to make sure to use it.

To install Sam Windell's fork of SublimeKSP, [please refer to this guide](https://github.com/nojanath/SublimeKSP).


### Install Koala snippets

Koala features **150+ new functions and constants**. In order to optimize the time required to write your scripts, we have set up a set of custom snippets for Sublime Text 3.

A snippet is a single file which contains a "shortcut" to a specific function. When you write one of Koala's function, Sublime Text 3 will give you suggestions of the currently available functions: once you have found the function you were looking for, you just have to hit <kbd>Enter</kbd> and the auto-completion system will add the function to your script.

Koala's snippets, once again, have been created using the marvelous [KSP Snippet Maker](https://github.com/SamWindell/KSP-Snippet-Maker) by Sam Windell.

To install Koala snippets from Package Control:

1. Open the Command Palette from the Tools menu or <kbd>Command</kbd><kbd>Shift</kbd><kbd>P</kbd> (OS X) or <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>P</kbd> (Windows)
2. Type "Install Package". This command executes Package Control.
3. Type "Koala" and select "Snippets for Koala - An advanced KSP library for developers"
4. Hit Enter to install
5. Restart Sublime


# Download Koala library

**Starting from v2.0.0, Koala is available as a package on Package Control**. 
After you downloaded it, you will have to copy all the library files to the folder where your KSP script is. We will see how to do this later.

1. Open the Command Palette from the Tools menu or <kbd>Command</kbd><kbd>Shift</kbd><kbd>P</kbd> (OS X) or <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>P</kbd> (Windows)
2. Type "Install Package". This command executes Package Control.
3. Type "Koala" and select "Koala - An advanced KSP library for developers"
4. Hit Enter to install
5. Restart Sublime
