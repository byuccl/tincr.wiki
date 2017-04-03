# Visual Studio Code #

[Visual Studio Code](https://code.visualstudio.com/) is an open source source code editor developed by Microsoft for Windows, Linux and OS X. It includes support for debugging, embedded Git control, syntax highlighting, intelligent code completion, snippets, and code refactoring.

## Setup Tincr in VS Code ##

1. [Clone the Tincr repository](Clone-Tincr)
1. Install Visual Studio Code
    1. Download [Visual Studio Code](https://code.visualstudio.com/) for your platform
        * <a href="https://code.visualstudio.com/Docs/?dv=win" target="_blank">Windows</a>
        * <a href="https://code.visualstudio.com/Docs/?dv=linux64" target="_blank">Linux 64-bit</a> (<a href="https://code.visualstudio.com/Docs/?dv=linux32" target="_blank">32-bit</a>)
        * <a href="https://code.visualstudio.com/Docs/?dv=osx" target="_blank">OS X</a>
    1. Follow the VS Code [setup documentation](https://code.visualstudio.com/Docs/editor/setup)
1. Install the [TCL Language Support Extension](https://marketplace.visualstudio.com/items?itemName=rashwell.tcl)
    1. Open VS Code
    1. Click on the <img src="https://code.visualstudio.com/images/extension-gallery_extensions-view-icon.png" width="32" height="32" /> icon in the activity bar
    1. Search for the extension titled `TCL` by `rashwell`
    1. Click `Install`
    1. Restart VS Code to enable the extension
1. Open the Tincr directory
    1. "File" -> "Open Folder..."
    1. Navigate to the folder where you cloned Tincr (e.g. `D:\code\tincr`)
        1. It will have a `.git` folder in it
    1. Press "Select Folder"
1. You're all set!

## How to use VS Code ##

* Pull changes from a remote
    1. Click on the ![Git](https://cdn.rawgit.com/Microsoft/vscode/master/src/vs/workbench/parts/git/browser/media/git.svg) icon
  