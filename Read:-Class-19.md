Socket.io namespaces:

- With socket.io you can namespace your sockets in order to separate concerns within the application by separating communication channels as well as minimize resources used.

Creating a custom namespace:
```
// create a namespace by using the .of() method
// must have the forward slash
const space = io.of('/namespace);

// use the namespace
space.on('connection', socket => {...});

// On the client side
const socket = io('/namespace');
```
- What this does is create a namespace off of the original socket.io server, and therefore this is like having two servers that can receive and emit messages through connected clients over sockets.

Rooms:
- Within each namespace you can also define arbitrary channels that sockets can join/leave

Example:
```
space.on('connection', socket => {
// This subscribes the socket to a given channel
  socket.join('room name');
});

// to use the room
space.to('room name').emit('event name');
```