**RethinkDb.Driver** is a ReQL driver for [RethinkDB](http://rethinkdb.com/). This driver is closely ported from the official **Java** driver. Architecturally, both the **Java** driver and **C#** driver are very similar. This **C#** driver has some extra language features that add some expressiveness over the **Java** driver (such as anonymous type optional arguments). 

This driver also aims for 100% API compatibility and ReQL completeness with the official drivers. This driver is generally considered a super-set of features of the official **Java** driver.

### Getting Started
**NuGet Package [RethinkDb.Driver](https://www.nuget.org/packages/RethinkDb.Driver/)**

```
Install-Package RethinkDb.Driver -Pre
```
If you're using **CoreCLR**, you may need to manually restore  `Microsoft.Extensions.Logging` references from:
```
dnu restore --fallbacksource https://www.myget.org/F/aspnetvnext/api/v2/
```

### Documentation

You should be able to follow all the examples found in the official [ReQL documentation](http://www.rethinkdb.com/api/javascript/) for the ***Java*** driver. However, the official **Java** driver documentation is *unavailable* at the time of this writing. In the meantime, the ReQL **JavaScript** API documentation can suffice.

The **C#** driver supports additional integrated language ReQL features such as anonymous type arguments. The documentation for the extended **C#** driver features can be [found here](https://github.com/bchavez/RethinkDb.Driver/wiki/Additional-C%23-Driver-Features).

* [Query Examples](https://github.com/bchavez/RethinkDb.Driver/blob/master/Source/RethinkDb.Driver.Tests/Examples.cs#L25)
* [Differences Between the C# and Java driver](https://github.com/bchavez/RethinkDb.Driver/wiki/Differences-Between-C%23-and-Java-driver)
* [Additional C# Driver Features](https://github.com/bchavez/RethinkDb.Driver/wiki/Additional-C%23-Driver-Features)
* [Setting up Logging](https://github.com/bchavez/RethinkDb.Driver/wiki/Protocol-Debugging)

#### Blog Posts
* [Getting Started with RethinkDB and ASP.NET 5](http://www.khalidabuhakmeh.com/getting-started-with-rethinkdb-and-asp-net-5)

### Driver Development
If you're interested in making a contribution or want to build the driver manually, these pages will be helpful.
* [Contributing](https://github.com/bchavez/RethinkDb.Driver/blob/master/CONTRIBUTING.md)
* [Getting Started](https://github.com/bchavez/RethinkDb.Driver/wiki/Getting-Started)
* [Unit Tests](https://github.com/bchavez/RethinkDb.Driver/wiki/Unit-Tests)
* [Protocol Debugging](https://github.com/bchavez/RethinkDb.Driver/wiki/Protocol-Debugging)