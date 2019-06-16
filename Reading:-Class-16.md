Notes on event-driven programming in Node.js:

Event driven programming: A logical pattern thatconfine our programming within to avoid issues of complexity and collision. 

- Event handler: callback function that is called when an event is triggered
- Main loop: listens for event triggers and calls the associated event handler

EventEmitter: Node module

You use EventEmitter like:
```
const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;
```
- This allows us to utilize event-driven programming in node.

You can then use the EventEmitter:
```
myEventEmitter.on('some custom event name', <some function>);

function someFunc(param) {
  myEventEmitter.emit('some custom event name', param);
}
```
- In this example, the .on() method is placed on myEventEmitter, so when the someFunc() function is called, the .emit() method will set off the .on() event firing off the event handler.

To remove event listeners use the removeListener or removeAllListeners methods.
  - Note: You must pass a reference to the exact function you want to remove with removeListener(). Therefore, you must make sure that the function reference is available from that place in your code.

Example: 
```
myEventEmitter.on('some custom event name', <some function>);

myEventEmitter.removeListener('some custom event name', <some function>);
```

- When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously.
- Also, every event set by an event listener are called synchronously in the order in which they were registered.
- You can use setImmediate() or process.nextTick() methods to have control over the event listener flow.
  - setImmediate() runs tasks asynchronously.


 