Notes on functional vs. class components in react:

There are a few key differences between the two, so lets start with syntax:
```
// A functional component would look something like:
function Name(props) { ... }

// A class component would look something like:
class ClassName extends React.Component { ... }

// In class you also have to use the render method, whereas in functional you do not

function Name(props) {
  return (
    ...
  )
}

class ClassName extends React.Component {
  render() {
    return (
      ...
    )
  }
}
```

Interestingly enough, the class syntax gives us something that the functional syntax does not:
```
class ClassName extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      message: "Hello, I am state!"
    }
  }
}
```
As shown above, the class syntax gives us the the ability to define and use state, as well as pass state in our application. On top of this but it also allows us to use useful lifecycle hooks in our code as well to gain more control over our component as well as over our state. 

With all of this said, it seems as if you should only use the class syntax, although it can be argued and my preference that the functional syntax should be used if you do not need state or lifecycle methods in your component. This is because the class syntax is still bringing to us added behavior which means that the class component is going to be "heavier" than a functional component. Therefore you should still make use of functional components where appropriate.  