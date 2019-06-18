Notes on event driven node cont:

# Event Driven node 

Backend events examples:
  1. Sending a message in a chat app
  2. an error occurs
  3. someone signs in
  4. a response is sent back to the user
  !! Anything is worthy of emitting an event !!

- Emitting event on front end:
  1. Register handler to an event on specific element
  2. We take an action on that specific element
  3. DOM/jQuery emits the event

-  Emitting event on back end:
  1. Register handler to a custom event
  2. emit event using .emit() method

- These events work very well with promises
  - When working with promises, or even async await, use them to control the flow of the promise chain and then use the event emitter to control smaller tasks that branch out from that flow. 
  - For example, if you have a readfile and writefile processes wrapped in function, maybe you want to control error handling by emitting an event which calls a handleError() function.
  - Another example could be if you had some middleware for a route, and throughout that middleware you emitted certain events which changed the request object as it travels, or alters the user of something. 

Example:
```
const myFunc = (str) => {
  return Promise((resolve, reject) {
    // If not a string, emit the error event passing in the message
    if (typeof str !== 'string') events.emit('error', 'Not a string');
  });
};

// Register the error event and handleError function to events
events.on('error', handleError);

function handleError(message) {
  throw new Error(message);
}

```