# Developer Resources #

Tincr is released under the [GPL version 2 license](https://github.com/bradselw/tincr/blob/master/LICENSE).

Please feel free to [contribute](Pull-Requests) to Tincr.

* An excellent [tutorial](https://www.tcl.tk/man/tcl8.5/tutorial/tcltutorial.html) on Tcl 8.5
* [Eclipse](http://www.eclipse.org/) has a Tcl plugin - it can be found in their [Dynamic Languages Toolkit](https://eclipse.org/dltk/)
* Tincr adheres to the test-driven development (TDD) software development process - it comes with a framework for executing [unit tests](tincr_test)
* A great [resource](http://www.vogella.com/tutorials/EclipseGit/article.html) for using Eclipse with Git

## Setup an IDE ##

* [Eclipse](Setup-Eclipse)
* [Visual Studio Code](Setup-Visual-Studio-Code)

## Updating Tincr's Documentation ##

Tincr's API documentation is generated from source code using [Doxygen](http://www.stack.nl/~dimitri/doxygen/). Any time that you make a change to Tincr, we ask that you also update the documentation if appropriate. This can be done by adding/updating comments in the source code according to the [Doxygen guidelines](https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html#tclblocks), and re-generating the documentation. Instructions for generating the documentation is listed below:

1) [Download Doxygen](http://www.stack.nl/~dimitri/doxygen/download.html)
    - [Windows](http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.13-setup.exe)
    - [Linux](http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.13.linux.bin.tar.gz)
    - [Mac OS X](http://ftp.stack.nl/pub/users/dimitri/Doxygen-1.8.13.dmg)
1) [Install Doxygen](http://www.stack.nl/~dimitri/doxygen/manual/install.html)
1) Launch Doxywizard
1) Load the `Doxyfile`
    1) `File` -> `Open...`
    1) Navigate to `%TINCR_PATH%\docs\Doxygen`
    1) Select `Doxyfile` and click `Open`
1) Generate the documentation
    1) Click on the `Run` tab
    1) Click `Run doxygen`
    1) Wait for the process to complete
1) Done! You are ready to commit your changes.

## More Information ##

* [Working with Forks](Forks)
* [Pull requests](Pull-Requests)
* [Bugs](Bugs)

## Tips ##
* The `tincr::refresh_packages` command will reload all Tincr packages. This is useful when testing changes you've made to Tincr without needing to restart Vivado