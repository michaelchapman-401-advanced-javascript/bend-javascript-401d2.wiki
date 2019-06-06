router.param(name, callback): Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. 

- The callback is local to the route on which it is defined and will only be called once.
- The behavior of the router.param can be altered by passing only a function.
- The parameters of the callback function:  
1. req
2. res
3. next
4. The value of the name parameter.
5. The name of the parameter.

- Example: 
```
router.param('id', (req, res, next, id) => {
  console.log('This is router.param function');
  next();
});
```