Set the `Perf7` project to be the startup project by right clicking and choosing "Set as startup project". 

Make sure that the current configuration is set to Release (check the dropdown in the toolbar). 

Then go to:

```
Debug -> Performance Profiler
```

Click on "CPU Usage" and click "Start". 

What's slow here? It looks like it's spending all of it's time doing this:

```
System.Security.Cryptography.Rfc2898DeriveBytes.GetBytes(int)
```

There's no way that we can improve the performance of an internal function. But how about we run a bunch of them in parallel? 

## Performance Monitor

Let's measure how much of our CPU is being utilised before we parallelise our application. Open the start menu on your machine and type "perfmon". Run the "Performance Monitor" application. Then click on `Performance -> Monitoring Tools -> Performance Monitor`.

Right click on the graph and click `Add Counters`.

In the `Available counters` panel, click on wierd "Processor" dropdown and select `% Processor Time`. 

In the `Instances of selected object:` panel, click on all of the numbers starting from 0 (these are your CPU cores).

Then click the Add button. It should look something like this:

![perfmon counters](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/perfmon1.png)

Now run the application. What do you see in your graph? Hopefully something like this:

![perfmon before](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/perfmon2.png)

Post whatever you get in slack. Now change all of the code after the `Stopwatch stopwatch = Stopwatch.StartNew();` line to this:

```c#
ConcurrentBag<int> threads = new ConcurrentBag<int>();
ConcurrentBag<string> output = new ConcurrentBag<string>();

Parallel.ForEach(people, (person, loopState) =>
{
    threads.Add(System.Threading.Thread.CurrentThread.ManagedThreadId);

    string encrypted = StringCipher.Encrypt(person.ToString(), "my passphrase is this");

    output.Append(encrypted);

    System.Threading.Interlocked.Increment(ref i);
    if (i % 100 == 0)
        Console.WriteLine(i);
});

stopwatch.Stop();

Console.WriteLine("Unique threads created: " + threads.Distinct().Count());
Console.WriteLine("Execution time of loop: " + (stopwatch.ElapsedMilliseconds / 1000).ToString("N2") + " seconds");
```

Run the application again. How long does the application take to run now? How many threads were created? How many of your CPU's were being utilised? Hopefully you will see something like this:  

![perfmon after](https://raw.githubusercontent.com/rocklan/workshop-performance/master/images/perfmon3.png)

Great job! 