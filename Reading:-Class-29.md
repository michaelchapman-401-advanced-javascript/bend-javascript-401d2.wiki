Props.children notes:

Props.children is an incredibly useful tool which allows you the ability to render elements inside of components as their children from the parent component. For example:

```
// First we can create a functional component called form which returns basic form elements
class Form = (props) => {
  return (
    <form>
      // Thanks to props.children, when we render this element in the App component we will be able to render elements that will be children to this form
      {props.children}
    </form>
  );
}

class App extends React.Component {
  render() {
    return (
      <Form>
        // When mounted on the dom this button will be a child of the <form> elements in the Form component
        <button type="submit" onClick="this.handleClick">Click Me!</button>
      </Form>
    )
  }
}
```

In the example above we can see that due to using props.children we can now define child elements from the parent component. This can be insanely useful for several different circumstances where you may not want to add the children of certain elements from the component where those elements are being rendered. 

A more realistic example could be if we had state that changed in the parent that we wanted to pass as child text to a child component without wanting to have to pass the state as props. For example: 

```
class Message = (props) => {
  // We can start to simplify our syntax here thanks to props.children rather than using this.props which would want a <p> tag
  return <section>{props.children}</section>;
}

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      message: 'Hello World'
    }
  }
  render() {
    return (
      <Message>
        // We can include the <p> tag here where the code has become more readable and simplified
        <p>this.state.message</p>
      </Message>
    )
  }
```

This example works the same way as the first but with a more realistic instance. Here we are utilizing props.children in a way that allow us to simplify our code and make it more readable. 