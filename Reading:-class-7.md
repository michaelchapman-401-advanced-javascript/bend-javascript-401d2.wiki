Notes:

#Express router

##Router:
- Router is like a mini express application which provides:
  - .use
  - .get
  - .param
  - route
- Essentially, Express router is a mini express 
  application with only the routing stuff.

- Example:
```
  // defines instance of express.Router()
  var router = express.Router();

  // Implement routes
  router.get('/', (req, res) => {
    res.send('im the home page!');
  });

  router.get('/about', (req, res) => {
    res.send('im the about page!'); 
  });

  // Apply routes to the express.Router() instance
  app.use('/', router);
```

- This is powerful because we can create multiple 
  express.Router() instances and apply them to the 
  application.
  - For example you could have basic routes, authentication routes,
    and API routes.
  - This also allows applications to be more modular and flexible.

##Middleware:
- Route middleware in express is a way to do something before a request is processed.
  - Things like checking if user is authenticated, logging data, etc.

- Example:
```
  // Defines instance of express.Router()
  var router = express.Router();

  // Middleware for every request
  // use router.use to define middleware
  router.use((req, res, next) => {
    // Console.log each request
    console.log(req.method, req.url);

    // Go to route:
    next();
  });

  // Implement routes
  router.get('/', (req, res) => {
    res.send('im the home page!');
  });

  router.get('/about', (req, res) => {
    res.send('im the about page!'); 
  });

  // Apply routes to the express.Router() instance
  app.use('/', router);
```

- The order in which you place your middleware is the order they will run

##Defining multiple routes:
- You can define multiple routes for one path using app.route()

- Example:
```
  app.route('/login')

    .get((req, res) => {
      res.send('Do stuff');
    });

    .post((req, res) => {
      res.send('Do stuff');
    });
```
- Here I defined two actions for the /login route