Set the `Perf4` project to be the startup project by right clicking and choosing "Set as startup project". 

Make sure that the current configuration is set to Release (check the dropdown in the toolbar). 

Then go to:

```
Debug -> Performance Profiler
```

Click on "CPU Usage" and click "Start". 

It may be difficult to work out what's slow by looking at the code view. What does the "Hot Path" show?

You should see a line that looks something like this:

```
[External Call] System.String.Concat(string, string) - 56%
``` 

Joining two string by using `+=` can be quite slow, as it needs to allocate a new string each time. Try running the memory profiler and see how much memory is being allocated. Post a screenshot of your memory allocation.

Now try replacing the `string output` object with a StringBuilder. Comment out the `string output` line and declare a StringBuilder:

```c#
var people = GetPeople();

// string output = "";

StringBuilder output = new StringBuilder();
```

change the `output += person.Tostring()` line to this:

```c#
output.Append(person.ToString());
```

and change the final AppendAllText line to this:

```c#
System.IO.File.AppendAllText(outputFileName, output.ToString());
```

Now run the memory profiler again and post your result.

