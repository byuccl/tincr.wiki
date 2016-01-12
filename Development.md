# Developer Resources #

Tincr is released under the [GPL version 2 license](https://github.com/bradselw/tincr/blob/master/LICENSE).

Please feel free to [contribute](Pull-Requests) to Tincr.

* An excellent [tutorial](https://www.tcl.tk/man/tcl8.5/tutorial/tcltutorial.html) on Tcl 8.5
* [Eclipse](http://www.eclipse.org/) has a Tcl plugin - it can be found in their [Dynamic Languages Toolkit](https://eclipse.org/dltk/)
* Tincr adheres to the test-driven development (TDD) software development process - it comes with a framework for executing [unit tests](tincr_test)
* A great [resource](http://www.vogella.com/tutorials/EclipseGit/article.html) for using Eclipse with Git

## Set up Eclipse ##
1. [Create an account](https://github.com/join) at GitHub.com
1. [Download](https://eclipse.org/downloads/) and install Eclipse
1. Install the [Dynamic Languages Toolkit](https://eclipse.org/dltk/) Tcl plugin for Eclipse
  1. In Eclipse, navigate to "Help" -> "Install new software..."
  1. In the dropdown labeled "Work with:", select "Mars - http://download.eclipse.org/releases/mars"
  1. Expand "Programming Languages" and check the box next to "Dynamic Languages Toolkit - TCL Development Tools"
  1. Proceed through the rest of the installer, restart when prompted
1. Clone the Tincr repo from GitHub
  1. In Eclipse, navigate to "File" -> "Import..."
  1. In the dialog that comes up, expand the folder "Git", select "Projects from Git", and press "Next"
  1. Select "Clone URI" and press "Next"
  1. Paste the following into the "URI" textbox: "https://github.com/bradselw/tincr.git"
  1. Enter your GitHub credentials if you wish and press "Next"
  1. Select the branches you want to clone and press "Next"
  1. Enter the directory where you want to clone the repo (i.e. "C:\code\git\tincr") and press "Next"
  1. Select "Import using the New Project Wizard" and press "Finish"
1. Create a Tcl project for Tincr
  1. In the "New Project" dialog, expand "Tcl" and select "Tcl Project", and press "Next"
  1. Name your project (i.e. "tincr")
  1. Select "Create project at existing location" and browse to the path to the repo you cloned in the previous step (i.e. "C:\code\git\tincr") and press "Next"
  1. Remove everything from the build path except the "tincr" and "tincr_test" top-level folders
  1. Press "Finish"
1. Install Tincr
  1. Create an environment variable named TINCR_PATH and set it to the root of the local Tincr repo (i.e. "C:\code\git\tincr")
  1. Copy "pkgIndex.tcl" from the "install" directory in the repo to the following directory in your Vivado installation: "<path to Vivado install>\tps\tcl\tcl8.5"

## Submit a Pull Request ##
Whenever features are added or bugs are fixed, these should be submitted via a pull request. Below outlines how to fix a bug in master using Eclipse:

1. Make sure there is an issue filed for the work you will be doing. In this example, we will be fixing [issue #1](https://github.com/bradselw/tincr/issues/1)
1. Create a "topic branch"
  1. Change to the branch that you would like to submit the fix to. In this case, I switched to "master"
  1. Create a new branch from the current branch
    1. Right-click on the root node in Script Explorer
    1. Team -> Switch To -> New Branch...
    [[images/eclipse_new_branch_context_menu.png]]
    1. Give the branch a name and check "Configure upstream for push and pull"
    [[images/eclipse_new_branch_form.png]]
    1. Click "Finish"
1. Make your changes
1. Commit your changes and push to remote
  1. Right-click on the root node in Script Explorer
  1. Team -> Commit...
  [[images/eclipse_commit_context_menu.png]]
  1. Fill out the form: First line should be a short description, the rest should be a longer description
  [[images/eclipse_commit_form.png]]
  1. Click "Commit and Push" to commit your changes to your local branch and push to the remote server
  1. Click "Ok" on the summary page

## Tips ##
* The `tincr::refresh_packages` command will reload all Tincr packages. This is useful when testing changes you've made to Tincr without needing to restart Vivado