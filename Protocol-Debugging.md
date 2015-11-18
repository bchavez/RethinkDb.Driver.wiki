### .NET Framework / Mono Logging
Debugging the JSON protocol can be useful when debugging driver issues. This driver uses `Common.Logging` for the logging infrastructure. To enable driver protocol logging add the following to your **App.config** (or **Web.config**):

```
  <configSections>
    <sectionGroup name="common">
      <section name="logging" type="Common.Logging.ConfigurationSectionHandler, Common.Logging" />
    </sectionGroup>
  </configSections>

  <common>
    <logging>
      <factoryAdapter type="Common.Logging.Simple.ConsoleOutLoggerFactoryAdapter, Common.Logging">
        <arg key="level" value="TRACE" />
        <arg key="showLogName" value="false" />
        <arg key="showDateTime" value="false" />
      </factoryAdapter>
    </logging>
  </common>
```

`Common.Logging` allows customization of the log level and allows use of different log adapters for popular logging libraries like **NLog** or **log4net**.

##### Log Levels
 * `TRACE` - Logs the AST JSON sent to the server and the JSON response.

### CoreCLR Logging

**CoreCLR** logging is handled by **[`Microsoft.Framework.Logging`](https://github.com/aspnet/Logging)**.

Use the RethinkDB `EnableRethinkDbLogging()` extension method on an instance of `ILoggerFactory` to enable logging in startup code as shown in the example below:

```
loggerFactory.MinimumLevel = LogLevel.Debug;
loggerFactory.AddConsole(LogLevel.Debug);
loggerFactory.AddDebug(LogLevel.Debug);
loggerFactory.EnableRethinkDbLogging();
```

##### Log Levels
 * `DEBUG` - Logs the AST JSON sent to the server and the JSON response.

------

### Query Debugging
If you're concerned the a C# driver is sending an invalid AST query, you can compare C# AST query sent to the server with the official JavaScript driver in the RethinkDB web-admin console.

There's two ways to find the JSON AST from the web-admin console:

##### Option A: Using `r.expr` and `.build`
Thanks to [@neumino](https://github.com/rethinkdb/rethinkdb/issues/4812#issuecomment-147144128) the following will output the AST in the web-admin console:

```
r.expr(
  r.table("foo").map(function(x) { return x.merge({foo: "bar"})}).build()
  // Or <your_query>.build()
)
```

##### Option B: Using Chrome Developer Console
1. Browse to the RethinkDb web-admin console.
2. Select the RethinkDB **Data Explorer**. 
3. Open up the Chrome developer console.
4. Select the *Sources* tab, and press F8 to pause script execution.
5. After the script pauses, check your breakpoint is inside `cluster-min.js`.
  * If your breakpoint is in another file, press F10 and skip over function calls until you're inside `cluster-min.js`.
6. Once inside `clsuter-min.js` type the following in the JavaScript console: `n.timers`. You'll get output similar to:
	* `Object {1: Object, 2: Object}`
6. Next, disable the timers by typing:
	* `driver.stop_timer(1)`
	* `driver.stop_timer(2)`
7. Press F8 to resume script execution. 
8. Select the *Network* tab, and clear the requests.
9. Now finally, type your query in the **Data Explorer** and press *Run*.
10. Your query's AST is in the HTTP request ***payload*** for network traffic named `?conn_id=hash`. For example, running `r.now()` translates to:
	* `[1,[103,[]], {global args}]`

Using the debugging technique above, you can compare the C# driver's AST output with the JavaScript AST to help you locate any AST discrepancies.
