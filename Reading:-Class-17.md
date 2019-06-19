Notes on event driven node cont:

# Transfer Control Protocol

TCP:
  - Protocol for transporting data over networks
  ! Think about mail system when thinking about TCP !

OSI:
  - The internet is essentially just a bunch of routers
  - Our computers are edge devices
  - Transfering data happens at the physical layer
  - In each router the data moves back to the network layer getting turned into packets
    - They are modified at this layer and then sent back to physical layer to move to next router

TCP vs. UDP:
  ! Essentially this gets boiled down to, do we care of the reciever gets all of the data or not !

  - TCP is where we follow this system of rules where a direct known connection is made between two computers
    and there is communication on if data was recieved or not
    - Creates a socket connection that is left open between two computers therefore making data transfer 
      faster
    - Before any data is transfered this connection is made between the two devices by talking to one another
    - At this point the data begins the transfer
    - Stateful process
    - EXAMPLE: This is like mail traveling through the postal system
  ! Use TCP when you want to assure the receiver receives all of the data without loss !

  - UDP (user datagram protocol): 
    - No connection is made, data is simply sent and travels along previously undetermined routes
      - Any router could pick up this data
      - There is still times where we want UDP over TCP, for example when you don't care about the 
        data getting passed, or don't care about data loss because this is a less consuming process
      - Stateless process
      - EXAMPLE: This is more like a radio signal
  ! These are just different ways of talking to a computer !


What we need to know moving forward as devs:
  - This thing exists: Adam explains that he has been asked about this in interviews
  - We only really need to worry about the application and transport layer, everything outside of that is a 
    black box

EXAMPLE:

``` 
// require Nodes net module
const net = require('net');

// Create a new socket
const client = new net.Socket();

// This socket will be what connects to the server in server.js
client.connect(3001, 'localhost', () => console.log('Socket in app.js created!'));

// This will listen for data coming from connected sockets
client.on('data', () => {
  console.log('I got data');
});

// This will send a stringified object back to the socket
client.write(JSON.stringify(payload));

```