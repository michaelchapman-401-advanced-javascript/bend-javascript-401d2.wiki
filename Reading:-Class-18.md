Notes on Socket.io

- Enables real-time bidirectional communication
- used for real time web applications
  - This is an application which functions within a period that the user senses as immediate or current.

Requiring socket io:
```
// creates a new socket.io instance attached to the HTTP server
const io = require('socket.io')(http);

// When someone connects
io.on('connection', () => {...});

// When someone disconnects
io.on('disconnection', () => {...});
```
- Sockets work based on events, hence the connection/disconnection

To send messages over the socket:
```
// this will send 'message' to the connected client
socket.send('message');
```

- You can also create custom events using the socket.emit function

Example:
``` 
// in the server
socket.emit('testEvent', {param: 'this is the parameter});

// in the client
socket.on('testEvent', data => console.log(data.param);
// console.logs: 'this is the parameter'
```
- Event emitting works both ways, therefore the client could also emit an event to the server

- There are other ways to use socket.io as well. For example you can also create nameSpaces for your sockets and within nameSpaces you can create rooms. 
  - These are used to separate concerns so that sockets connections and listeners don't listen to the wrong connections therefore you can have more control over your application.
