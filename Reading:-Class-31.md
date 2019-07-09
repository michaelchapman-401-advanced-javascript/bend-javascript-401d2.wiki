# Redux notes:

Redux is a library which is a predictable state container for JS apps. 

Redux is particularly useful in large apps which large amounts of states getting passed around that is hard to manage. 

Redux solves this problem by taking that state and putting it all into one data store.

A basic redux store will be instantiated like this:

```
import { createStore, combineReducers, applyMiddleware } from 'redux';

// Simple middleware
import reporter from './middleware/reporter.js';

// Bring in the reducer
import doTheThingsReducer from './reducers.js';

let reducers = combineReducers({
  stuff: doTheThingsReducer,
});

export default () => createStore(reducers, applyMiddleware(reporter));
```

What this does, when called will create a new store where your applications state will live!

Now, in the example above you may have noticed the reducer. What the reducer does is contain a bunch of options when making changes to state so that you are doing the correct modification on the correct state. A basic reducer file could look something like this: 

```
let initialState = { foo: 'bar' };

export default (state = initialState, action) => {
  let { type, payload } = action;

  // Switch rather than if statements to better control what is going on
  switch (type) {
    case 'CHANGE':
      return { foo: Math.random() };

    default:
      return state;
  }
};
```

When you want to make a change to certain state you can have a change method which calls this function and hits this 'CHANGE' case and runs whatever is inside of it in order to change the state. 

The cool thing about this is, if you have multiple reducers that need to run the change, redux will go and find all of the 'CHANGE' cases and run all of those in order to change all of the appropriate state. 

The process looks like this: GO to the reducer with an action in mind, the reducer will find that case and run the action which modifies the state in the store and that state change will be reflected on the dom!