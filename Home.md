Welcome to the workshop-performance wiki!

## Install the prerequisites

- [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/)
- [Dot Net Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.1)
- [LocalDB](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb?view=sql-server-ver15)

## Getting started

- Shut down all non-essential applications! Hopefully you only need your browser open with one tab, visual studio, slack and zoom
- Open Visual Studio
- Download the source code by going to `File -> Clone Repository`, and enter `https://github.com/rocklan/workshop-performance`, putting it somewhere like `c:\code\workshop-performance` 
- Open the `c:\code\workshop-performance\src\perf.sln` solution by going `File -> Open -> Project/Solution` and selecting the `c:\code\workshop-performance\src\perf.sln` file
- Right click on the `perf1` project and choose `Set as startup project`
- Run the app by going to `Debug -> Start without Debugging`

It should display something like this:

![program1 output](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/output-program1.png)


## Release build

The first step is to set all of your projects to be a "Release" build. This is so the code that is being profiled is compiled with optimizations. Go to:

`Build -> Configuration Manager -> Release`

And set the "Active solution configuration" to Release, and then set all project configurations to be release:

![release mode config](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/release-mode.png)

## Running the profiler

Go to:

`Debug -> Performance profiler`

**Uncheck** any existing option (this UI makes no sense!) and check "CPU Usage", and click the gears icon. Enable CPU Profiling, and set the CPU sample rate to 1000 samples per second:

![cpu usage in profiler](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/cpu-usage.png)

Click Ok. Under "Analysis Target" click "change target" and make sure it's set to "Startup Project". Now go ahead and click **start**!

## Troubleshooting and fixing execution time

The first time you run the profiler it often hangs at "Starting diagnostics session", and sometimes it randomly hangs when ending a session. Just hit cancel and try again. You might need to restart Visual Studio if you are unlucky.

The program should take at least 5-10 seconds to execute - if it does, skip to the next section tiled "profiler output". If it takes less than 5 seconds, you want to change this because each dotnet application incurs a startup time of 1-2 seconds, and you want the profiler to ignore it. So, if the program executes in under 5 seconds on your machine, edit the `Program.cs` file and change this line:

```
while (peopleWritten < 1000)
```

Set the number to 5000 and try it again.

## Profiler output

Once successful you should see something like this:

![profiler output](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/profiler-output1.png)

If you click on the "Filter" dropdown (over to the far right) you can uncheck the "Show External Code", and check "Hide Native Code". You'll want to change this later, but in the short term, this makes it easier to see what's going on.

If you click on the "show details" link, you should see the Caller/Callee section:

![caller callee](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/profiler-caller-callee.png)

Click around and see if you can figure out what's going on. 

If you click on `perf.Program.Main()` and see the message "Source information is not available because PDB's are not loaded", right click on the `perf.Program.Main(System.String[])` line and click "Load Module Symbols".  Then scroll down, hopefully you can see what your program is spent doing all it's time! 

Once you have that breakdown, screenshot it and paste it into slack.

## Navigating the profiler

If you're waiting for others to finish, have a look at the four different views under "Current View":

- Caller/Callee provides a nice way to click around your application 
- Call Tree gives you the wonderful "Expand Hot Path" button
- Modules is handy to see what Dotnet calls your app is spending it's time doing
- Functions gives you a breakdown per function

Now have a look at the code and try to fix the underlying problem. What is it spending all of it's time doing? How would you reduce the number of times it's doing that? 

Try something that you think might help and then go to `Debug -> Relaunch Performance Profiler` to see if you've fixed the issue.


