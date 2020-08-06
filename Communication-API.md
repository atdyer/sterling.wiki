Communication between Sterling and a model finding tool such as Alloy or Forge is made possible using the [WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API). The model finding tool acts as the web server and Sterling acts as the client. Messages between the two are sent as strings, and this document defines how we encode various commands and data into the strings so that the client and server can understand each other.

## Sterling &#8594; Server

These are messages sent from Sterling to the server.

| String | Variables | Notes | Example |
| --- | --- | --- | --- |
| `ping` |  | Ping the server to check that the connection is still alive | |
| `current` |  | Request the current instance | |
| `next` |  | Request the next instance | | 
| `contrast` | | Request a contrasting case for the current instance | |
| `EVL:{id}:{expression}` | <ul><li><strong><code>id</code></strong> - A integer ID unique among all other requested expression evaluations</li><li><strong><code>expression</code></strong> - The expression to be evaluated</li></ul> | Request evaluation of an expression. The integer ID is used to associate the response from the server with the correct request. | `EVL:0:Atom$0.field`|

## Server &#8594; Sterling

These are messages sent from the server to Sterling

| String | Variables | Notes | Example |
| --- | --- | --- | --- |
| `pong` |  | Respond to check that the connection is still alive | |
| `EVL:{id}:{expression}` | <ul><li><strong><code>id</code></strong> - A integer ID unique among all other requested expression evaluations</li><li><strong><code>expression</code></strong> - The result of evaluating the expression</li></ul> | Send the result of a successfully evaluated expression | `EVL:0:{Atom$1->Atom$2}` |
| `EVL:{id}:ERR:{message}` | <ul><li><strong><code>id</code></strong> - A integer ID unique among all other requested expression evaluations</li><li><strong><code>message</code></strong> - The error message describing why the expression could not be evaluated</li></ul> | Send the result of an expression that generated an error | `EVL:1:ERR:Invalid expression` |
| `XML:{instance}` | <ul><li><strong><code>instance</code></strong> - The instance data in XML format</li></ul> | Set the instance currently displayed in Sterling | `XML:<instance>...</instance>` |
| `CST:{instance}` | <ul><li><strong><code>instance</code></strong> - The instance data in XML format</li></ul> | Set the contrasting case for the current instance | `CST:<instance>...</instance>` |
