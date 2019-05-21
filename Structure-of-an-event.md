An event is essentially a Map, but with added elements to better fit LogHub usage.

### Values

Any map entry can be access in LogHub's DSL using `[ key ]`. If the value is a map, keys can be chained, using a very simple syntax: `[ key1 key2 ]`. 

### Timestamp

Each event store a timestamp, that can be accessed using the syntax `[ @timestamp ]`. It's a `java.util.Date` object.

### Meta

Each event can be decorated with some meta, that will usually not send to simple Encoder like String or terminal sender like Elastic. High level serializer like Msgpack will send them.

Values can be accessed in the DLS by prefixing the name value with a `#`: `[ #key ]`.

### Context

Each receiver create a custom context that stores specific informations for this receiver like IP address for network-based socket.

If the connexion is authenticated, this context also provides authentication informations in a `java.security.Principal` object.