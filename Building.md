**How to build?**

Here is a dependency graph showing how packages/projects depend on each other.

**HINT:** right click on image and "open image in new tab" to see enlarged version!

![gtkmm dpendency](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/Redesign/projects/Readme/dependency-graph.png)

Beside arrows showing dependency you can also see current status by color meaning following:
```
green: Finished and/or tested solutions.
blue: Unfinished solutions, but functional.
purple: Suspended and no longer maintained.
Red: These solutions might fail on run-time (be carefull).
White: These do not exist yet but will be added one day.
```

* You are advised to understand how properties work in case you start to build
solutions that are marked with color other than green, so that you can adjust
them according to these simple rules.

It's worth noting in the image above that some of the projects are optional such as
pcre and freeglut, some projects are just single headers such as unistd and dirnet,
while others are both full projects and required to build before dependent projects.

Also it's worth noting the above graph does not include many optional
packages but you can find their names in readme files of individual solutions, in
case if you want to build these to.


Now when you understand how to resolve dependencies and in which order to build read following
before building your first project:

* Projects and Visual Studio solutions are located in **msvc-140** folder.
* msvc-140 folder is "usually" within directory of the package, ie.
>D:\Github\Visual-Studio-gtkmm\projects\"package name and version"\msvc-140
* Each solution has a "readme file" with information what to do
* These readme files also contain past failure notes and tell how to fix them in case they come back.
* It is possible things won't go the way they should, these solutions has been tested for debug x64 mostly
so taking that configuration to compare to other is very good idea!
* Eventhough it may look like project inherits all the rules because there are no bold settings present
keep in mind that some projects both, do not inherit nor override any settings, so this yet another hint
on on what to do if you run out of ideas
* Some projects and/or solutions already have some "non-default" settings, make sure you understand
what these do before changing them by reading the [MSDN](https://msdn.microsoft.com/en-us/)
on how to use MSVC compiler and other stuff that comes with Visual Studio.
* Make sure you run test projects after successful compilation in order to be sure that everything
works as it should, for example you definitely do not want to go back from GTK+ to gettext and recompile
everything just because you were too lazy to test dependent libraries.

You will need to check following macros found in certain properties:
* **DRIVE**    (the drive letter on which your cloned repository resides)
* **REPO_DIR** (the path to the repository)
* **SRC_DIR**  (the path to the sources)

Eventhough these macros are already set, checking them does not cost much time.
The Drive and Repo directory macros are set only once, while sources directory must be set for
each solution separately.

Keep in mind that there are some projects which can not be built by just hitting the "Build" button
and expecting Visual Studio will do the rest, some sources need to be configured by using
configuration files which you will find in configuration directory inside msvc-140 folder.
See readme of solution in question to learn how to configure (it's not hard)
It is possible that some of these files are outdated so you may need to check their contents in case
of errors.

This should be enough information to let you get started, more will be added in the future. Good luck!
