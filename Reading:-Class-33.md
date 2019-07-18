Notes on context:

Context is a way to pass state through components without needing to pass state along nested components. With context you can pass state to the entire applications components without the need to pass state individually through child components. 

To create the context:

```
export const CountContext = React.createContext();
```

This gives our react project a context we can use to give context to our components to feed them state. 

A standard context provider class can look like this:

```
class CountProvider extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0,
      // when this statement is hit the changeCountIncrement will run
      incrementCounter: this.changeCountIncrement,
      // when this statement is hit the changeCountDecrement will run
      decrementCounter: this.changeCountDecrement
    };
  }

  // This method changes the state count + 1
  changeCountIncrement = count => {
    console.log("hello");
    this.setState({ count: this.state.count + 1 });
  };

  // This method changes the state count - 1
  changeCountDecrement = count =>
    this.setState({ count: this.state.count - 1 });

  // This context is what we wrap the application with to provide the context to our application
  render() {
    return (
      <CountContext.Provider value={this.state}>
        {this.props.children}
      </CountContext.Provider>
    );
  }
}

export default CountProvider;
```

Now we have to wrap the app in this context: 

```
class Main extends React.Component {
  render() {
    return (
      <CountProvider>
        <App />
      </CountProvider>
    );
  }
}
```

And we can consume state like:

```
class Incrementer extends React.Component {
  render() {
    return (
      <section>
        // This gives the component access to state and state methods
        <CountContext.Consumer>
          {count => {
            return (
              <>
                <button onClick={count.incrementCounter}>Incrementer</button>
              </>
            );
          }}
        </CountContext.Consumer>
      </section>
    );
  }
}
```