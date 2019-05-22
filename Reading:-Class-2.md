We learned about inheritance, specifically delegating behavior from one constructor to other constructors in both constructor, factory, and class styles. This is super helpful when writing code especially when you're trying to make less brittle and more flexible code as well as speed up the code writing process because rather than duplicating behavior between constructors you simply pass the information down the line. For example, passing behavior from one constructor to another can look like this:

```
class Vehicle {
  constructor(name, wheels) {
    this.name = name;
    this.wheels = wheels;
  }

  drive() {
    return 'Moving Foward';
  }

  stop() {
    return 'Stopping';
  }
}

class Car extends Vehicle {
  constructor(name, wheels) {
    super(name, wheels);
  }
}
```

In this example, Vehicles behavior is getting inherited by Car with the extends keyword. This would look different using the constructor and function methods. The class method simply reduces how much code you could write but under the hood works the same way as the constructor syntax. 