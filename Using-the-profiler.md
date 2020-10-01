## Install the prerequisites

- [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/)
- [Dot Net Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.1)
- [LocalDB](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb?view=sql-server-ver15)

## Getting started

- Open Visual Studio
- Download the source code by going to `File -> Clone Repository`, and enter `https://github.com/rocklan/workshop-performance`, putting it somewhere like `c:\code\workshop-performance` 
- Open the `c:\code\workshop-performance\src\perf.sln` solution by going `File -> Open -> Project/Solution` and selecting the `c:\code\workshop-performance\src\perf.sln` file
- Right click on the `perf1` project and choose `Set as startup project`
- Run the app by going to `Debug -> Start without Debugging`

It should display something like this:




## Release build

The first step is to set all of your projects to be a "Release" build. This is so the code that is being profiled is compiled with optimizations. Go to:

`Build -> Configuration Manager -> Release`

And set the "Active solution configuration" to Release, and then set all project configurations to be release:



## Running the profiler

Go to:

`Debug -> Performance profiler`

**Uncheck** any existing option (this UI makes no sense!) and check "CPU Usage", and click the gears icon. Enable CPU Profiling, and set the CPU sample rate to 1000 samples per second:

Then click **start**!

The program should take at least 5-10 seconds to execute. If it takes less than than, edit the `Program.cs` file and change this line:

```
while (peopleWritten < 1000)
```

Set the number to 5000 and try it again.


The first time you run the profiler it often hangs at "Starting diagnostics session" or "Ending diagnostics session". Just hit cancel and try again.


