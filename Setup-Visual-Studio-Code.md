# Visual Studio Code #

[Visual Studio Code](https://code.visualstudio.com/) is an open source source code editor developed by Microsoft for Windows, Linux and OS X. It includes support for debugging, embedded Git control, syntax highlighting, intelligent code completion, snippets, and code refactoring.

## Setup Tincr in VS Code ##

1. Install Git
    1. Download [Git](http://git-scm.com/download) for your platform
        * <a href="http://git-scm.com/download/win" target="_blank">Windows</a>
        * <a href="http://git-scm.com/download/linux" target="_blank">Linux</a>
        * <a href="http://git-scm.com/download/mac" target="_blank">OS X</a>
    1. Follow the instructions
        1. Be sure to either install Git Bash or add Git to your PATH
1. Clone the Tincr repository
    1. Open Git Bash (or a console if you didn't install it)
    1. Navigate to the directory where you want to clone the repo (i.e. `cd D:/code`)
        1. Note, Git will create a folder called `tincr` when we clone the repo
    1. Clone the Tincr repo using this command: `git clone https://github.com/byuccl/tincr.git`
1. Install Visual Studio Code
    1. Download [Visual Studio Code](https://code.visualstudio.com/) for your platform
        * <a href="https://code.visualstudio.com/Docs/?dv=win" target="_blank">Windows</a>
        * <a href="https://code.visualstudio.com/Docs/?dv=linux64" target="_blank">Linux 64-bit</a> (<a href="https://code.visualstudio.com/Docs/?dv=linux32" target="_blank">32-bit</a>)
        * <a href="https://code.visualstudio.com/Docs/?dv=osx" target="_blank">OS X</a>
    1. Follow the VS Code [setup documentation](https://code.visualstudio.com/Docs/editor/setup)
1. Install the [TCL Language Support Extension](https://marketplace.visualstudio.com/items?itemName=rashwell.tcl)
    1. Open VS Code
    1. Press F1 and type `ext install` in the pop-up
    1. Select `Extensions: Install Extension` and press Enter
        * VS Code will show a drop-down with all available extensions
    1. Find the extension labeled `TCL Language Support` and select it
        * You can type `tcl` to filter the set of results
    1. Click on the ![download](https://cdn.rawgit.com/github/octicons/master/svg/cloud-download.svg) icon to install the extension
    1. Restart VS Code to enable the extension
1. Open the Tincr directory
    1. "File" -> "Open Folder..."
    1. Navigate to the folder where you cloned Tincr (i.e. `D:\code\tincr`)
        1. It will have a `.git` folder in it
    1. Press "Select Folder"

## How to use VS Code ##

* Pull changes from a remote
    1. Click on the ![Git](https://cdn.rawgit.com/Microsoft/vscode/master/src/vs/workbench/parts/git/browser/media/git.svg) icon
  