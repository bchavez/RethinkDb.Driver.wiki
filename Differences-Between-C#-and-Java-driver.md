<img src="./differences.jpg" />

There are very few differences between the official **Java** and **C#** driver. The minor differences are outlined here:

#### Naming Conventions
The **C#** driver follows .NET naming conventions when composing and running ReQL queries. The following example shows some casing differences:

```
//Java
r.table("marvel").getAll("man_of_steel").optArg("index", "code_name")
                 .run(conn);
//C#
R.Table("marvel").GetAll("man_of_steel").OptArg("index", "code_name")
                 .Run(conn);
```

-------

#### Internal Architecture Differences

This section mostly only pertains to *contributors* and *driver developers*.
##### Serialization
The only major difference internally between the **C#** and **Java** driver is the **serialization** and **deserialization** process. The **C#** driver uses the industry standard [**Newtonsoft Json.NET**](http://json.net/) library. The **C#** `Converter` class is mostly used as a configuration hub for the **Newtonsoft** serializer where as the **Java** `Converter` class is directly involved in converting ReQL **pesudo types**.

##### Networking
Most of the networking code relies on an async/await pattern for processing responses from the **RethinkDB** server. The **Java** driver doesn't have these constructs. The internal design notes for these details are [outlined here](https://github.com/bchavez/RethinkDb.Driver/issues/15#issuecomment-159059703) in the **Internal Design Notes** section.
