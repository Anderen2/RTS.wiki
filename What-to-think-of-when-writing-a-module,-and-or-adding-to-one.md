**1. Use the availible debugging tools and functions**
   * shared.DPrint("module", level, "message") instead of using print. A golden rule is that its better to use it too much, than too little
   * debug.ACC("command", functionpointer, info="A brief description", args=How many arguments which is needed) AddConsoleCommand is useful for testing new stuff. Just try to keep the same structure on things aka. (commandname should be module_shortcommand)
   * When i get the profiler done, try to use it over every bunch of code you may think is slow or expensive.


**2. Keep things seperate, and induvidual**
   * Every module should be more or less plug and play, aka. easy to replace with a new one if nessesary, like if we ever needed to switch soundengine, we should only need to switch out code in the sound scripts.
   * "Keep on the topic", a module should more or less only be about one subject at the time, if you need to link it to more, make more submodules, and one main. An example on this is: 
`if (collidingWithFloor() && (getRenderState() != INVISIBLE))
{
    sendClientData(mesg);
    playSound(HIT_FLOOR);
}`
If someone ever wanted to fix something in this module, he would have to know both Physics, Rendering, Networking and Sound management. Aka 4 big modules to fix one possibly simple bug. Try to keep this from happening, if you have a lot of crossmodule use in one code, try to split it up instead. Like split it into NetObj, SndObj, 3dObj, PhysObj, and one MainObj where you tie it all together. More info about this on http://www.gameprogrammingpatterns.com/component.html


**3. Keep it simple, and clean**
   * Try to sort things good. Render stuff(Things drawn on screen) should go in engine/Render, Sound stuff in engine/Sound, etc. 
   * Use function names which make sense, atleast gives some idea of what it is doing (I myself have to be harder towards myself here :P )
   * Remove old code, don't just comment it out, it will just clutter things. No need to save on old code. We got git and commits for that task.


**4. Use git**
   * Dont clutter git with unnessessary files, like logs, external tools, tempfiles, windows/linux/osx files etc. Make sure you have a .gitignore file which works, and filters out these
   * Better to commit often than rare. This way we can see how the project progresses, and got old ideas to go back to if the current ones fail. Try to commit atleast once per feature added, or bug fixed.
   * Use the Issue Tracker, close done issues, create new ones if you find a bug, or feel that we miss a feature. Also, comment on changes when you close the issue, more preferably link to the commit which fixed it aswell.

That should be all :)