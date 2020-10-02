If you want to see what objects your application is currently holding in memory, you can use the **Diagnostic Tools** for this. 

Set **perf1b** as your startup project.

Change your configuration to Debug.

Go to:

`Debug -> Windows -> Show Diagnostic Tools` and you should see this:

![memory profiler1](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/memory-profile1.png)

In the gears icon, only enable "Memory Usage".

Open `perf1b.Program.cs` file and add 2 breakpoints, one after each `TODO` line. 

Then go to `Debug -> Start Debugging`. 

When your application breaks, go to the memory usage tab and click "Take Snapshot":

![memory profiler2](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/memory-profile2.png)

. Then:

* Step over the current line by pressing F10 
* Click "Take Snapshot"
* Continue running the application by pressing F5 
* Once the application hits the next breakpoint, click "Take Snapshot".

How many more objects have been allocated in memory between snapshot 1 and snapshot 2?

While your application is running, click on the third snapshot. Can you see how many instances of perf.Person exist? What is the name of the first person?





