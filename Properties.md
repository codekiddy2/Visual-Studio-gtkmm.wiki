**Why do I need to read about properties?**

Visual-Studio-gtkmm projects heavily depend on properties, they help configure
settings that are common to all projects or to certain projects.

To read more what they are see ![This link](https://msdn.microsoft.com/en-us/library/ms171352.aspx)

In Visual-Studio-gtkmm each project inherits multiple properties, some of these
are common to all projects within solution (solution level property)
some are common to dll's, some are common to debug/release build and so on and so forth.

The difference between building so many projects without properties or with is like walking around the globe
by foot vs flying by plane.

How properties inherit each other is best explained by looking at the image below:

**HINT:** right click on image and "open in new tab" to see enlarged version!

![Visual Studio gtkmm](https://raw.githubusercontent.com/codekiddy2/Visual-Studio-gtkmm/msvc-140/readme/images/properties%20graph.png)


Each solution/project you found in "projects" folder inherit exactly the same settings
and properties in certain order depending on different things:
* The target against which you compile (x64 or x86)
* Build type (debug or release).
* Also when you build, you build each solution separately, and because
not all solutions compile with the above "raw" settings there are
certain settings that apply only to the projects within solution, so it makes sense
that each solution contain its own specific settings such as common include headers,
or ie. to disable /RTCc flag under which many projects can not pass run-time check.

We "Read" the above graph like so:

(**NOTE:** following steps are already set, no need to change anything)

* Red colored properties are first which are added first to the project, of course we do not
add them all, instead we choose our target and build type, ie. debug x64, and then
add the base_debug_64.props to the project, which will automatically "pull" other needed
properties.
* In second step (blue colored) we choose what kind of application we build, ie. DLL, and then we
add base_dll.props to the project, which will automatically "pull" the gtk_stack property.
* Finally (green colored) we add solution_name.props, ie. solution_fontconfig.props, which you then edit with
settings specific to that solution.
* Of course not all settings apply to entry solution but there are times when some project
can not pass tests or it need a setting specific to that project only, Only in that case
we modify project settings individually, all other settings **MUST** be inherited by the project.
* White colored properties are not used during compilation, their purpose is to build projects once all
the libraries are built. There are Visual Studio project templates which you can use to build final projects,
these templates use only white colored properties.

Remember, if project does not inherit all the setting then all this has absolutely no sense!
If project does not respect inherited values our compilation will be fooled by "hidden"
settings, and debugging will be extremely hard.

And of course here are the benefits of this approach:
* When you open project settings or solution level property page you are able to quickly see
bold settings, and figure out on which flags projects fails, or what is special
about this project.
* all outputs share the same CRT
* all libraries/dll's share common naming converntion and extension:
```
   $(TargetName).lib     (static library)
   $(TargetName).dll.lib (import library)
   $(TargetName).dll.exp (export library)
   $(TargetName).dll     (shared library)
```
* only one compiler version is used to compile
* all outputs share exactly the same compiler settings
* single setting modification on low level properties has indirect impact
on all the projects.
