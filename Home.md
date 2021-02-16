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

Great! You're all setup and ready for the workshop. 

