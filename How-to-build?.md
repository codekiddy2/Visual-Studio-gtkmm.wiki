Before building these projects some initial steps should be done:

Here is a list minimum required tools which you will need
to install into some path that does **NOT** contain spaces.
for example: **C:\MyStuff**

```
Windows SDK 8.1 (recommended to install before Visual Studio 2013)
Visual Studio 2013
CMake
nasm assembler
mozilla-build
Python3
7-Zip (do not use Windows zip, WinRar and such, 7-Zip only!)
MSYS2 (used to compile icons...)
```
And also few additional tools:
```
Debugging Symbols
GVim (You definitely do not want to read open source readme files with notepad)
```

Note about above MSYS2, it is hard to build icons with mozilla-build system because
mozilla-build has outdated tools, with MSYS2 you can install most recent tools
needed to compile gnome-icon-theme... (more info in project folder).

Once you have all these tools, make sure you both read, and fully understand
project dependencies and properties inheritance by reading the appropriate wiki entries.

Now when you understand how to resolve dependencies and in which order to build read following
before building your first project:
* You will find 2 branches here, the master is updated weekly or monthly, and does not fully work, if you want most recent stuff checkout Redesign branch on which I'm actively working.
* Clone this repository so that you end up with **D:\GitHub\Visual-Studio-gtkmm\**
* The above is important because many projects and settings depend on this fixed path!
* Each solution has a readme with package version and link to the official website
containing the package you need.
* Download and extract packages into **D:\GitHub\Visual-Studio-gtkmm\projects\**
ie. **D:\GitHub\Visual-Studio-gtkmm\projects\"package-name-package-version".**
* Once you do so open up Visual Studio solution from **msvc-120** folder and follow instructions,
each solution has a "readme file" with information what to do...
* Because this projects are not fully finished yet, make sure you check each solution and/or project before hitting the "Build" button, to make sure it follows the rules from property pages.
* Eventhough it may look like project inherits all the rules because there are no bold settings present
keep in mind that some projects both, do not inherit nor override any settings, and these are the most
hard to detect, so take your time to inspect these. (it's time consuming task, but I hope to finish that one day)
* Some projects and/or solutions already have some non-default settings, make sure you understand
what these do before changing them by reading the [MSDN](https://msdn.microsoft.com/en-us/) pages on how to use MSVC compiler and other stuff that comes with Visual Studio 2013.
* Make sure you run test projects after successful compilation in order to be sure that everything
works as it should, for example you definitely do not want to go back from GTK+ to gettext and recompile
everything just because you missed something.

You will need to check following macros found in certain properties:
* **DRIVE**    (the drive letter on which your cloned repository resides)
* **REPO_DIR** (the path to the repository)
* **SRC_DIR**  (the path to the sources)

eventhough these macros are already set, you will need to ensure they are correct just in case
If I miss-configured something.
The Drive and Repo directory macros are set only once, while sources directory must be set for
each solution separately.

Keep in mind that there are some projects which can not be built by just hitting the "Build" button
and expecting Visual Studio will do the rest, some sources need to be configured by using
configuration files which you will find in configuration directory inside msvc-120 folder.
See readme of solution in question to learn how to configure.
It is possible that some of these files are outdated so you may need to check their contents in case
of errors.

This should be enough information to let you get started, more will be added in the future. Good luck!