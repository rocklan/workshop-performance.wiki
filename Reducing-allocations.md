Set the `Perf6` project to be the startup project by right clicking and choosing "Set as startup project". 

Make sure that the current configuration is set to Release (check the dropdown in the toolbar). 

Then go to:

```
Debug -> Performance Profiler
```

Click on "CPU Usage" and click "Start". 

It may be difficult to work out what's slow by looking at the code view. What does the "Hot Path" show?

You should see a line that looks something like this:

```
[External Call] System.Security.Cryptography.MD5.MD5+Implementation.ctor()
``` 

a ctor() is the MD5 constructor. Try moving the `using (MD5 md5 = MD5.Create())` statement to be the outermost loop like so:

```c#
using (MD5 md5 = MD5.Create())
{
    for (int i = 0; i < 20; i++)
    {
        ...
``` 

Now run the memory profiler again and post your result. Where's the bottleneck now?

