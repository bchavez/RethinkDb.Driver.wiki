**RethinkDb.Driver** is a ReQL driver for [RethinkDB](http://rethinkdb.com/). This driver is closely ported from the official **Java** driver.

This C# driver strives for 100% API compatibility and ReQL completeness.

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

### Driver Development
* [Getting Started](https://github.com/bchavez/RethinkDb.Driver/wiki/Getting-Started)
* [Unit Tests](https://github.com/bchavez/RethinkDb.Driver/wiki/Unit-Tests)
* [Protocol Debugging](https://github.com/bchavez/RethinkDb.Driver/wiki/Protocol-Debugging)

