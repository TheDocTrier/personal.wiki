The GUI library is a bunch of functions that have been put together for the simple purpose of making it easier on ComputerCraft programmers to create nice looking CC interfaces. If you need an example of any of the functions in action just click on them to be directed to their specific wiki page. 

----

*screen* = [[gui.createSet(*monitor*)|gui.createSet]] 

Returns a table containing all the necessary functions to create an interface. The interface will write to the monitor specified in the variable *monitor*, which must be the already wrapped to a supported peripheral object. 

----

[[*screen*:draw()|gui.mDraw]]

Renders out the interface information stored in *screen* to the monitor specified in gui.createSet(). The draw function renders interface objects in their stack order which is not always obvious. This is a key reason why you shouldn't have objects in the same gui set that overlap each other. Even though you can figure out exactly which one will come out on top, it's more flexible to instead use the function gui.drawLayers(...), putting the overlapping objects in different sets. 

----

**Unfinished**