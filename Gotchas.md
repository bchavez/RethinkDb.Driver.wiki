## GOTCHA!
You have entered the forest of goblins! A collection of **gotchas goblins** to lookout for when using the driver or they may cost you pain and headaches. Being aware of these **gotchas** will help you slay goblins should you encounter them in your journey to greatness. Take heed the warnings from your forefathers and foremothers for they have distilled onto you the knowledge so that you may succeed.  ***Beware, ugly goblins ahead!***

---------

#### `$reql_type$` all up in my `JObject`
This ***won't*** work:
```
var items = Table("foo").RunAtomAsync<IEnumerable<JObject>>(conn);
```
This **will**:
```
var items = Table("foo").RunAtomAsync<JArray>(conn);
```
See [Issue 65](https://github.com/bchavez/RethinkDb.Driver/issues/65).

---------

#### `if (expr == null)` and the spirit of `NullReferenceException`

If you are building dynamic queries using ReQL terms, you might do something like:
```
if( expr == null )
```
And you'll get a mysterious exception. However, this will work:
```
if( ReferenceEquals(expr, null) )
```
See [Issue 55](https://github.com/bchavez/RethinkDb.Driver/issues/55).

---------




