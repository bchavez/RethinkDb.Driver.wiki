<img src="./Goblin.jpg" />

You have entered the forest of goblins! A collection of **gotchas goblins** to look out for when using the driver or they may give you pain and headaches. Being aware of these **gotchas** will help you slay goblins should you encounter them on your journey to greatness. Take heed the warnings from your forefathers and foremothers for they have distilled onto you the knowledge so that you may succeed.  ***Beware, ugly goblins ahead!***

---------

#### Avoid using `DateTime.MinValue` in your types

Bad things happen when `DateTime.MinValue` is used. For example, you might be tempted to use `DateTime.MinValue`:

```
DateTime.MinValue = 1/1/0001 12:00:00 AM
```

The minimum [date time supported by RehtinkDB](https://www.rethinkdb.com/docs/dates-and-times/java/#technical-details) is:
```
1/1/1400
```
You will run into problems trying to store `0001` when the minimum is `1400`. Use `DateTime?` **nullable** to indicate a time has not been set.

See [Issue 49](https://github.com/bchavez/RethinkDb.Driver/issues/49) and [66](https://github.com/bchavez/RethinkDb.Driver/issues/66). Additionally, **.NET Core** `DateTime.MinValue` calculations are different between **Windows** and **Linux** platforms. See [dotnet/corefx:Issue 9019](https://github.com/dotnet/corefx/issues/9019).

The moral of story: Use `DateTime? foo = null` for `MinValue`.

---------

#### `$reql_type$` all up in my `JObject`
This ***won't*** work:
```csharp
var items = Table("foo").RunAtomAsync<IEnumerable<JObject>>(conn);
```
This **will**:
```csharp
var items = Table("foo").RunAtomAsync<JArray>(conn);
```
See [Issue 65](https://github.com/bchavez/RethinkDb.Driver/issues/65).

This also applies for the `.RunChanges<T>` run helper. `.RunChanges<JObject>` is just a simple wrapper for `.RunCursor<Change<JObject>>`. If the desired call is `.RunChanges<JObject>` simply use `.RunCursor<JObject>()` instead. See [Issue 99](https://github.com/bchavez/RethinkDb.Driver/issues/99).

---------

#### `if (expr == null)` and the spirit of `NullReferenceException`

If you are building dynamic queries using ReQL terms, you might do something like:
```csharp
if( expr == null )
```
And you'll get a mysterious exception. However, this will work:
```csharp
if( ReferenceEquals(expr, null) )
```
See [Issue 55](https://github.com/bchavez/RethinkDb.Driver/issues/55).

---------
#### High CPU load, `ConnectionPool`, **.NET Core** and Linux

Some users have experienced high CPU usage with **.NET Core** in **Linux** environments when attempting to use the `ConnectionPool`. This isn't particularly an issue with the driver; however, the reason behind high CPU load has to do with DNS resolution and **IPv4** vs **IPv6** connection addressing. It is recommended that you only use **IPv4** addresses with connection pooling to avoid any high CPU load issues.

---------
#### Exception: `Threads may not SendQuery because the connection is shutting down`

You'll want to make sure there is no additional hardware (like load balancers) that exist between the client application and the RethinkDB database. Some network devices (like **HAProxy**) can interfere with the driver connection leading to intermittent connection issues that produce log messages similar to *"Threads may not SendQuery because the connection is shutting down."*

In more detail, the problem is the underlying **TCP/IP** connection getting closed (or reset). The error message indicates that the thread in charge of reading server responses off network socket received an exception from the operating system that a fatal networking error occurred. IE: The network error is fatal (and the driver failing hard and early in this case to prevent surprises) such as queries possibly being sent and responses never being read back. Additionally, setting the driver's *log level* to `Debug` can provide more information about the error.

---------