Set the `Perf9` project to be the startup project by right clicking and choosing "Set as startup project". 

Make sure that the current configuration is set to Release (check the dropdown in the toolbar). 

Execute the program by choosing `Debug -> Start Without Debugging`.

How long did the `StringConcat()`, `StringBuilder()` and `DynamicTypes()` functions take? How much memory did they allocate? 

## Unit testing performance

Go to `View -> Test Explorer` which should open the test explorer window.

Click the "Play" icon and run the test. In the "Test Detail Summary" section there should be a link that says "Open additional output for this result".  Scroll down to the bottom and look for a line that says `ConcatenatePeoplesNames() took:` - how long did it take?

Update the Assert line to a maximum speed that you're happy with depending on how it runs on your machine and what kind of performance you're happy with. Perhaps set it to the average plus 100ms:

```c#
Assert.Less(resultInMs, 300);
```

Now re-run your test and verify that it's passing. Now update the function to run slower:


```c#
[Benchmark]
public string ConcatenatePeoplesNames()
{
    System.Threading.Thread.Sleep(1000);
````

and run the test again. This time it should fail. Congratulation, you've caught a newly introduced performance problem before it hits production! 

