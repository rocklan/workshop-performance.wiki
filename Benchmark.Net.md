Set the `Perf9` project to be the startup project by right clicking and choosing "Set as startup project". 

Make sure that the current configuration is set to Release (check the dropdown in the toolbar). 

Execute the program by choosing `Debug -> Start Without Debugging`.

How long did the `StringConcat()`, `StringBuilder()` and `DynamicTypes()` functions take? How much memory did they allocate? Post your results in Slack.

## Unit testing performance

Go to `View -> Test Explorer` which should open the test explorer window.

Click the "Play" icon and run the test. In the "Test Detail Summary" section there should be a link that says "Open additional output for this result".  Scroll down to the bottom and look for a line that says `ConcatenatePeoplesNames() took:` - how long did it take?

Update the Assert line to a maximum speed that you're happy with depending on how it runs on your machine and what kind of performance you're happy with. Perhaps set it to the average plus 100ms:

```c#
Assert.Less(resultInMs, 300);
```

Now re-run your test and verify that it's passing. Now open the `StringTests.cs` file (inside `perf9b -> StringTests`) and update the function to run slower:


```c#
[Benchmark]
public string ConcatenatePeoplesNames()
{
    System.Threading.Thread.Sleep(1000);
````

and run the test again. This time it should fail. Congratulation, you've caught a newly introduced performance problem before it hits production! 

Now get this of this line that we just added and the test should pass again.

## Writing a new performance test

Shall we add another test? We need to verify that the `Md5Test.ComputeHashForNames()` doesn't get any slower. Let's add a new test inside the `Tests` class. You can try to write this yourself or copy and do the following:

Open the `StringTests.cs` file and inside the `Tests` class and add the following:

```c#
[Test]
public void ComputeHashForNames_Should_Run_Under_200ms()
{
    Summary summary = BenchmarkRunner.Run<Md5Test>();
    double resultInMs = summary.Reports[0].ResultStatistics.Mean / 1000000;

    TestContext.WriteLine("ConcatenatePeoplesNames() took: " + resultInMs);

    Assert.Less(resultInMs, 200);
}
````

Run the test and see what results you get. 

