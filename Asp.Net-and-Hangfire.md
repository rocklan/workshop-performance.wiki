Right click on the `perf-hangfire` project and select "Set as Startup Project".

Go to `Debug` -> `Start Without Debugging` (or hit control F5). This should start IIS Express, and your web browser. It should open the application and display a "People processor" page. If you click on the "People" item in the menu bar, you should see a list of people.

Now let's connect the performance profiler by choosing:

`Debug` – `Performance Profiler` -> `Change Target` -> `Running process`

Select the `dotnet` process and click ok.

Now make sure "Cpu Usage" is checked, and then click `Start`.

Back to your browser, go back to the home screen and click "Start Processing".

You should see your CPU usage jump up in the profiler. After it has finished you can click "Stop Collecting".

Now examine the hot path. What is the application doing most of the time?

## Fixing the issue

On my machine it's spending 25% of it's time trying to open a database connection! Let's fix that. Add the following code to the `PeopleDAO.cs` class:

```c#
    private SqlConnection _sc;

    public PeopleDAO()
    {
        _sc = new SqlConnection(_localDb);
        _sc.Open();
    }

    ~PeopleDAO()
    {
        _sc.Close();
    }
```

and also change the `UpdateHash` method to use this connection:

```c#
internal void UpdateHash(int personID, string hash)
{
    string sql = "update person set namehash=@namehash where personid=@personid";

    using (SqlCommand command = new SqlCommand(sql, _sc))
    {
        command.Parameters.AddWithValue("@personid", personID);
        command.Parameters.AddWithValue("@namehash", hash);
        command.ExecuteNonQuery();
    }
}
```

Now re-run the performance profiler, what do you see?

**Note** - this is not a great fix! It will only close your database connections when the `PeopleDAO` instance is disposed off. This could be a recipe for disaster! A much better approach would be to use dependency injection and use a per request instance of a DB connection. This example is just to illustrate how to performance profile and ASP.NET application.
