Notes on combining React with Socket.io

- You can use socket.io relatively easy in react. 
- The first thing you need is to install the dependency socket.io-client. 
- You can import this into your components like:
```
import io from "socket.io-client";
```  

- From here, you need to subscribe to the publishing socket.io:
```
const url = "http://localhost:3000";
const socket = io.connect(url);
```

- You listen for events like:
```
socket.on("incoming", payload => this.updateWords(payload));
```

- From here you can emit events like:
```
socket.emit("chat", this.state.typedInput);
```

An entire component can look like this:
```
import React from "react";
import io from "socket.io-client";

const url = "http://localhost:3000";
const socket = io.connect(url);

class MessageForm extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      outputMessage: ""
    };
    socket.on("incoming", payload => this.updateMessages(payload));
  }

  updateWords = words => {
    this.props.handleInboundMessages(Messages);
  };

  handleSubmit = event => {
    event.preventDefault();
    event.target.reset();
    
    // When the submit button is clicked this message is output
    socket.emit("chat", this.state.outputMessage);
  };

  handleNewMessage = event => {
    this.setState({ typedInput: event.target.value });
  };

  render() {
    return (
      <div>
        <h4>{this.state.message}</h4>
        <form onSubmit={this.handleSubmit}>
          <input
            name="outputMessage"
            placeholder="New Messages"
            onChange={this.handleMessages}
          />
        </form>
      </div>
    );
  }
}
```