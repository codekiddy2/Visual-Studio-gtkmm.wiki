Welcome to the Visual-Studio-gtkmm wiki!
This wiki will be fully updated once initial steps are done. For now here is a dependency graph:

**HINT:** right click on image and "open image in new tab" to see enlarged version!
![gtkmm dpendency](https://github.com/codekiddy2/Visual-Studio-gtkmm/blob/Redesign/projects/Readme/dependency-graph.png)

Beside arrows showing dependency you can also see current status by color meaning following:
```
green: Fully Re-designed solutions and projects.
blue: Solution and projects queued for Redesign. (current work)
Red: Fully Re-designed solutions, but under suspect.
White: These do not exist yet but will be added soon.
```

It's worth noting in the image above that some of the projects are optional such as
pcre and freeglut, some projects are just single headers such as unistd and dirnet,
while others are both full projects and required to build before dependent projects.

Also it's worth noting the above graph does not include wast majority of optional
packages but you can find their names in readme files of individual solutions, in
case if you want to build these to, good luck!

Make sure you visit the Properties wiki page to understand how properties are inherited.