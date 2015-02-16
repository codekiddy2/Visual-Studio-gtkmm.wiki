Following graph is in initial stage to show visually how properties inherit each other:
![Visual Studio gtkmm](https://raw.githubusercontent.com/codekiddy2/Visual-Studio-gtkmm/Redesign/projects/Readme/properties-graph.png)
Each solution/project you found in "projects" folder inherit exactly the same settings
and properties in certain order depending on different things, such as against which
target you compile (x64 or x86), and also build type (debug or release).
Also when you build, you build each solution separately, because of that there are
certain setting that apply only to the projects within solution, so it makes sense
that each solution contain its own settings.
