Set the `Perf9` project to be the startup project by right clicking and choosing "Set as startup project". 

Make sure that the current configuration is set to Release (check the dropdown in the toolbar). 

Execute the program by choosing `Debug -> Start Without Debugging`.

How long did the `StringConcat()` functions take? How much memory did it allocate? Post your results in Slack. Now we need to add an assert statement that verifies if the block of code took longer than we expected. Depending on the result that you found (as everyone's computer runs at a different speed), add the following assert statement at the bottom of the function:

```c#
[Test]
public void ConcatenatePeoplesNames_Benchmark()
{
    ...

    Assert.Less(resultInMs, 200);
}
```

I would also consider renaming the function to something more descriptive:

```c#
public void ConcatenatePeoplesNames_Should_Run_Under_200ms()
```

Run the test again and hopefully it will pass! Remember that depending on the speed of the computer your result may vary. So if you're running this on a build server you may get very different results.

Let's add two more blocks of code that we want to benchmark, so that we can compare the performance between using string concatenantion and using a string builder, and also using c# dynamic types.

Add the following two functions to the `StringTest` class:

```c#
[Benchmark]
public string StringBuilder()
{
    StringBuilder sb = new StringBuilder();
    foreach (var person in GetPeopleEnumerate())
    {
        sb.Append(person.ToString());
    }
    return sb.ToString();
}

[Benchmark]
public string DynamicTypes()
{
    StringBuilder sb = new StringBuilder();
    foreach (var person in GetPeopleDynamic())
    {
        sb.Append(person.CountryName + " - " + person.FirstName + " " + person.LastName + Environment.NewLine);
    }
    return sb.ToString();
}
```

Now run the application again. How long did the `StringConcat()` `StringBuilder()` and `DynamicTypes()` functions take on average? How much memory did they consume? Post your results in slack.


## Unit testing performance

Open the `perf9b` project and have a look at the `StringTests.cs` file. 

Go to `View -> Test Explorer` which should open the test explorer window.

Click the "Play" icon and run the test. In the "Test Detail Summary" section there should be a link that says "Open additional output for this result".  Scroll down to the bottom and look for a line that says `ConcatenatePeoplesNames() took:` - how long did it take?

Let's add an assert line so that our test will alert us if our code drops below a particular performance threshold. Add an Assert line to a maximum speed that you're happy with depending on how it runs on your machine and what kind of performance you're happy with. Perhaps set it to the average plus 100ms:

```c#
Assert.Less(resultInMs, 300);
```

Now re-run your test and verify that it's passing. 

Now let's verify that it's working. Let's slow down the function. Open the `StringTests.cs` file (inside `perf9b -> StringTests`) and update the function to run slower:


```c#
[Benchmark]
public string ConcatenatePeoplesNames()
{
    System.Threading.Thread.Sleep(1000);
````

and run the test again. This time it should fail. Congratulation, you've caught a newly introduced performance problem before it hits production! 

Now remove the line that we just added and the test should pass again.


## Writing a new performance test

Shall we add another test? We need to verify that the `Md5Test.ComputeHashForNames()` doesn't get any slower. Let's add a new test inside the `Tests` class. You can try to write this yourself or do the following.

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

