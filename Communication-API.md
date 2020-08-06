Communication between Sterling and an external tool such as Alloy or Forge is made possible using the [WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API). The model finding tool acts as the web server and Sterling acts as the client. Messages between the two are sent as strings, and this document defines how we encode various commands and data into the strings so that the client and server can understand each other.

## Sterling &#8594; Server

These are messages sent from Sterling to the server.

| String | Variables | Notes | Example |
| --- | --- | --- | --- |
| `ping` |  | Ping the server to check that the connection is still alive | |
| `next` |  | Request the next instance | | 
| `EVL:{id}:{expression}` | <ul><li><strong><code>id</code></strong> - A unique integer ID among all other requested expression evaluations</li><li><strong><code>expression</code></strong></li> - The expression to be evaluated</ul> | Request evaluation of an expression | `EVL:0:Atom$0.field`|

## Server &#8594; Sterling