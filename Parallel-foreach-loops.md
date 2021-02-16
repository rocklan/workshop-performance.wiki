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

There's no way that we can improve the performance of an internal function. But how about we run a bunch of them in parallel? Change all of the code after the `Stopwatch stopwatch = Stopwatch.StartNew();` line to this:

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

How long does the application take to run now? How many threads were created?

## Performance Monitor

Let's make 100% sure that we are using all of our CPU's.    