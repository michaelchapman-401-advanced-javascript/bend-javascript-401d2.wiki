Notes on Asynchronous Redux using Redux Thunk:

- Redux think is middleware which allows you to call action creators that return functions instead of objects.
  - The function receives the store's dispatch method which is used to dispatch regular synchronous actions inside the body of the function.

- Thunk is a concept in programming where a function is used to delay the evaluation/calculation of operations. 

- The most common use-case for redux thunk is to communicate asynchronously with an external API. 
  - Also, thanks to think this also allows us to make the request in our redux store rather than in our components. 

- For example if you wanted to make a request to an API server using redux thunk:

```
let api = "https://swapi.co/api/people/";

export const getAll = () => dispatch => {
  return fetch(api)
    .then(results => results.json())
    .then(results => {
      dispatch(get(results));
    });
};
```

- Basically all this function is doing is passing in dispatch to a function which will be returned due to only using the => from the getAll function. Due to that, this function is now able to make API calls and return the data to be stored in the state