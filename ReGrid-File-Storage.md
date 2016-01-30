#### What is ReGrid?

**ReGrid** is a file system driver on top of **RethinkDB**. **ReGrid** is similarly inspired by **GridFS** by **MongoDB**. With **ReGrid**, a large **4GB** file can be broken up into chunks and stored in **RethinkDB**. The figure below shows conceptually how **ReGrid** can distribute file chunks across a 3 node cluster.

<img src="ReGridFig1.png" style="width: 100%" />