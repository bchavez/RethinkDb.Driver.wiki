<img src="./crypto3.png" />

The **RethinkDb C# driver** is dual-licensed. Using SSL/TLS encryption features of the driver or connecting any part of the **RethinkDB C# driver** to [**Compose.IO**](https://www.compose.com/) requires a commercial license. Commercial licenses are sold by [**Bit Armory Inc**](http://www.bitarmory.com) and can be purchased at this link:

* **https://www.bitarmory.com/payments/rethinkdb**

After a commercial license subscription is purchased, an email containing a unique **license key** is emailed to the purchaser. As long as the subscription remains active, the legal entity is granted exclusive rights to use SSL/TLS encryption features of the **RethinkDB C# driver**. Any licensing / subscription issues can be worked out by contacting support@bitarmory.com or bchavez@bitarmory.com.

The instructions on connecting to [**Compose.IO** can be found here](#connecting-to-compose-io).

### RethinkDB Server Support

Currently, the **Linux** binary of **RethinkDB Server** is the only distribution of **RethinkDB Server** that supports TLS encryption. TLS encryption for **RethinkDB Server** on [**Windows**  is still pending](https://github.com/rethinkdb/rethinkdb/issues/5592).

The **RethinkDB C# client driver** supports connecting to TLS instances of **RethinkDB Server** on **Linux** from both **Windows** client apps and **Linux** client apps (via **.NET Core**).

|               | Linux<br />RethinkDB Server | Windows<br/>RethinkDB Server |
| ------------- |:-------------:|:-----:|
| C# driver running on **Windows**  | :white_check_mark: | :x: |
| C# driver running on **Linux**    | :white_check_mark: |   :x: |

-----

The following instructions walk through setting up TLS with **RethinkDB server** on **Linux**.

### Manual Server Setup

First follow the official documentation on generating a key (`key.pem`) and matching certificate (`cert.pem`) here: [RethinkDB Docs: Secure your cluster](https://rethinkdb.com/docs/security/).

Once a `key.pem` and `cert.pem` exist, an extra `--tls-ciphers` argument must be passed to `rethinkdb` to enable TLS cipher compatibility with **.NET**: 
```
user@test:~/# rethinkdb \
     --driver-tls-key key.pem \
     --driver-tls-cert cert.pem \
     --bind all \
     --tls-ciphers EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH:AES256-SHA
```

### Enabling Driver SSL/TLS

The following code enables SSL/TLS in the driver:
```
var conn = R.Connection()
    .Hostname("my.secure.rethinkdb.server.com")
    .EnableSsl(new SslContext
            {
                ServerCertificateValidationCallback = RemoteServerValidation
            },
        licenseTo: "Brian Chavez",
        licenseKey: "...purchased key..."
    )
    .Connect();
```
Assuming no auth password 

------

### Connecting to Compose.IO

