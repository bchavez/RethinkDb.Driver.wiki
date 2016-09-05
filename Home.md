<img src="https://raw.githubusercontent.com/wiki/bchavez/RethinkDb.Driver/GitHubBanner.png" style="max-width: 100%" />

**RethinkDb.Driver** is a ReQL driver for [RethinkDB](http://rethinkdb.com/). This driver is closely ported from the official **Java** driver. Architecturally, both the **Java** driver and **C#** driver are very similar. This **C#** driver has some extra language features that add some expressiveness over the **Java** driver (such as anonymous type optional arguments). 

This driver also aims for 100% API compatibility and ReQL completeness with the official drivers. This driver is considered a superset of features of the official **Java** driver.

### Getting Started
**NuGet Package [RethinkDb.Driver](https://www.nuget.org/packages/RethinkDb.Driver/)**

```
Install-Package RethinkDb.Driver -Pre
```

### Getting Help
###### Commercial Support
Independent commercial support and consulting are available for this ***community driver***. To ensure best practices in .NET, proper driver usage, training, and critical bug fixes for the **C#** ***community driver*** contact [**Brian Chavez**](https://github.com/bchavez) ([twitter](https://twitter.com/bchavez), [email](https://github.com/bchavez)) for more information. Commercial support for **RethinkDB** ***server*** out-of-scope of the **C#** ***community driver*** can be found [here](http://rethinkdb.com/services/). 

###### Community Support
[**Slack** (http://slack.rethinkdb.com)](http://slack.rethinkdb.com) is the primary means of getting help for free. When you signup, if you don't receive an invite, check your spam folder. The `#general` channel has many **RethinkDB** users willing to help. If your **C#** related question can't be answered by anyone tag **@bchavez** in your question.
### Documentation

Developers can follow the examples found in the official [ReQL documentation](http://rethinkdb.com/api/java/) for the ***Java*** driver. In general, the **C#** driver and **Java** driver are both API compatible.

The **C#** driver supports additional integrated language ReQL features such as anonymous type arguments. The documentation for the extended **C#** driver features can be [found here](https://github.com/bchavez/RethinkDb.Driver/wiki/Extra-C%23-Driver-Features).

* [Query Examples](https://github.com/bchavez/RethinkDb.Driver/tree/master/Source/RethinkDb.Driver.Tests/ReQL)
* [Extra C# Driver Features](https://github.com/bchavez/RethinkDb.Driver/wiki/Extra-C%23-Driver-Features)
* [Differences Between the C# and Java driver](https://github.com/bchavez/RethinkDb.Driver/wiki/Differences-Between-C%23-and-Java-driver)
* [Setting up Logging](https://github.com/bchavez/RethinkDb.Driver/wiki/Protocol-Debugging)

#### Tutorials and Blog Posts
* [Developer Preview: RethinkDB now available for Windows](http://rethinkdb.com/blog/rethinkdb-windows-preview/)
* [Getting Started with RethinkDB and ASP.NET 5](http://www.khalidabuhakmeh.com/getting-started-with-rethinkdb-and-asp-net-5)
* [Doing Stuff with RethinkDB](http://blog.hgaard.dk/doinng-stuff-with-rethinkdb/) - Building A Real-Time Dashboard with Serilog
* [Build a scalable, fault tolerant system with ASP.NET Core and RethinkDB on Docker Swarm mode]
(http://tutorials.pluralsight.com/microsoft-net/build-a-scalable-fault-tolerant-system-with-asp-net-core-and-rethinkdb-on-docker-swarm-mode)

#### Talks
<table>
        <tr>
            <td>
				<h5><a href="http://www.youtube.com/watch?feature=player_embedded&v=emjzNpKoNkM">The RethinkDB Java Driver</a><h5>
                <a href="http://www.youtube.com/watch?feature=player_embedded&v=emjzNpKoNkM"
                target="_blank"><img alt="Java Driver" border="10" height="180"                src="http://img.youtube.com/vi/emjzNpKoNkM/0.jpg" width="240"></a>
            </td>
        </tr>

</table>


### Driver Development
If you're interested in making a contribution or want to build the driver manually, these pages might be helpful.
* [Contributing](https://github.com/bchavez/RethinkDb.Driver/blob/master/CONTRIBUTING.md)
* [Getting Started](https://github.com/bchavez/RethinkDb.Driver/wiki/Getting-Started)
* [Unit Tests](https://github.com/bchavez/RethinkDb.Driver/wiki/Unit-Tests)
* [Protocol Debugging](https://github.com/bchavez/RethinkDb.Driver/wiki/Protocol-Debugging)
* [Threading Architecture](https://github.com/bchavez/RethinkDb.Driver/issues/15)
* [Connection Pooling Architecture](https://github.com/bchavez/RethinkDb.Driver/issues/17)
