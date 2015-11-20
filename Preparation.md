**Let's prepare!**


**Step 1**

Here is a list of tools that we need, please download
only latest stable version of tools.
Do not install any of them yet.

* Visual Studio 2015 [link](https://www.visualstudio.com/en-us/products/vs-2015-product-editions.aspx)
* Visual Studio Code [link](https://code.visualstudio.com/)
* Windows debugging symbols [link](https://msdn.microsoft.com/en-us/windows/hardware/gg463028.aspx)
* CMake [link](https://cmake.org/)
* nasm assembler [link](http://www.nasm.us/)
* mozilla-build [link](https://wiki.mozilla.org/MozillaBuild)
* Python3 [link](https://www.python.org/)
* 7-Zip [link](http://www.7-zip.org/)
* MSYS2 [link](https://msys2.github.io/)

You might already have some of these tools installed on your machine,
or you might also have some other tools that do the same thing as those
listed here, if so then please read on carefully!

There is a thing called [Directory structure](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/msvc-140/readme/directories.md)
which means that certain tools has to be installed into certain places.
For example you might have Visual Studio 2015 already installed in

>C:\Program Files (x86)

If so then you'll have to uninstall it from that location and reinstall
it into another location, because there are cases where code won't compile
if compiler is installed in some place that contains spaces.

Another example is that you might have WinRar or some other extraction tool
on your system, so you wonder why would you need 7-zip?

It's not that 7-zip is better or something but there are many cases where
various extraction utilities don't do stuff the way we need, long story short
please do not ignore these suggestions here, it's not worth frustration!

To read more which projects depend on which tools please see [This Link](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/msvc-140/readme/configuration.md)


**Step 2**

Before installing anything, you will need a parition with letter *"D"*
on your system ( D:\ ), if you do not have such partition re-assign existing one to *"D"*
or if you have only one partition (ie. C:\ ) then please create new
one and assign letter *"D"* to that partition.

If you ask why, the answer is that all the projects are configured so
that they depend on certain settings.

**Step 3**

Download my repository [link](https://github.com/codekiddy2/Visual-Studio-gtkmm)
click on "Download ZIP" button and extract contents ( not top folder )
to *D:\Github\Visual-Studio-gtkmm*
You should end up with following root directory containing projects and properties:

>D:\Github\Visual-Studio-gtkmm\

Again, it is important that not to extract somewhere else unless you understand
how to adjust projects and properties to use different paths.

**Step 4**

See [Directory structure](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/msvc-140/readme/directories.md)
to learn how directories will ( or should ) be created in *D:\Github*
Some will be created during tools installment, some during build process
and some must be create manualy. ( Packages and Install )


**Step 5**

We need to set up system locale
See [Locale Setup](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/msvc-140/readme/locale.md)

System local might change your keyboard settings, you can set your keyboard back
to previous settings but system locale should be as told in above link.

**Step 7**

Now it's time to install all the tools we downloaded!
Each setup program should ask you where to install it.
Please take care to install them into correct locations.
if unsure please again see [Directory structure](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/msvc-140/readme/directories.md)
to figure out where to install.

Not all of the tools need to be install into these locations,
the only exceptions are: 
* Visual Studio Code
* 7-zip
* Windows debuggings symbols

but for the sake of completenes I put them all into *D:\Github\Install*


**Step 7**

Next we need to add our tools to PATH.
See [PATH Setup](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/msvc-140/readme/path.md)


**Step 8**

Now we have the tools, and it's time to configure them so that they work the way we told them!

See [This link](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/msvc-140/readme/prepare%20MSYS2.md)
to learn how to prepare MSYS2

See [This link](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/msvc-140/readme/symbols.md)
to learn how to set up debugging symbols


**Step 9**

Now we have all but the actual code which to compile, (we'll call them packages from now on)
Each package has it's version number, and it's important you compile only those
package versions for which the projects has been configured!

While visiting official websites providing these packages you might see that there is a
newer version of package available, but please refrain from downloading package versions
other than mentioned to avoid frustration.

Some newer version packages simply do not work.

I'm updating projects every few weeks or month's to compile latest available sources.

Each solution contains at least one readme file, each of these readme files has the same
name and version as the actual package needed to build solution.

You need to read latest version readme file, there is everything you need including download link
to the official webpage containg the package.

There will be a lot of packages to download, that's why we created a folder

>D:\Github\Visual-Studio-gtkmm\Packages\

You download packages into

>..Packages\Compressed

and extract them into

>..Packages\Extracted

then copy and paste extracted package to

>D:\Github\Visual-Studio-gtkmm\projects\

The point is that "..Packages\Extracted" won't be modified, while packages in "..projects" directory
will be modified, so you'll always have a fresh copy of extracted package when needed.
