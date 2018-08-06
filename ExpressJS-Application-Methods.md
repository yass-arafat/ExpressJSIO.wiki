Welcome to the ExpressJSIO wiki!

## express.use()
For details: [Official Documentation](https://expressjs.com/en/api.html#app.use)

`express.use([path,] callback [, callback...])`
- To execute any middleware function/functions to a specific paths/routes we use express.use() method.
- A route will match any path that follows its path immediately with a “/”. For example: app.use('/apple', ...) will match “/apple”, “/apple/images”, “/apple/images/news”, and so on. For example:
`app.use('/',function (req, res, next) {
  console.log('Hello world');
  next();
});`
- Since path defaults to “/”, middleware mounted **without a path** will be executed for **every request** to the app.
For example, the following method without a path: 
`express.use(function(req, res, next){
next();
});`
- To access routes file from different location/folder we need app.use(). e.g. Suppose you have to routes in your **routes** folder where you have a file which needs to be routed **articles**. To provide access of those file you need to add following code to your app.js file. 
`let articles = require('./routes/articles');
app.use('/articles', articles);` It will revoke all required function which goes to route `/articles/....`
- Another middleware is **express.static** which is used for serving the content of the **public** directory to application directory. like `app.use(express.static(__dirname + '/public'));` 

## app.set(name, value)
- To set any value to a string/name this method is used.
- Certain special names are used to configure the server e.g. `env` `etag` `views` `view engine` etc. So you can't use those others are okay.
- Like if you want to set your **views** location to **views folder** the code is `app.set('views', path.join(__dirname, 'foldername'))`. To add template engine use `app.set('view engine', 'pug')`
- For more : [Official doc](https://expressjs.com/en/api.html#app.set)