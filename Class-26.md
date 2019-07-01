Notes on React:

React is an amazing javascript environment which allows you to create components and use JSX to formulate how your website is displayed. With react you can instantiate class components and then define methods, and then use JSX to control what elements are shown and where those elements should be rendered. For example:

```
import react, { Component } from 'react';

class App extends Component {
  render() {
    return (
      <h1>Hello World</h1>
    )
  }
}
```

In the above example, the class app extends the react Component and then renders and h1 to the DOM.
Inside of the return is where the JSX goes.
You can define methods above the render as well as define state.
For example:
```
import react, { Component } from 'react';

class App extends Component {
  constructor(props) {
    super(props);
    this.state = {
      greeting: 'Hello World'
    }
  }

  handleClick() {
    this.setState({ greeting: 'World Hello! });
  }

  render() {
    return (
      <h1>this.state.greeting</h1>
      <button onClick={this.handleClick}>Click Me!</button>
    )
  }
}
```
In the above sample we are now passing state into the h1 tag. When the button is clicked it will change the greeting state to world hello! and then that is what will be displayed in the browser since the contents of h1 is now controlled by the greeting state.