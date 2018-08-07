### The res object represents the HTTP response that an Express app sends when it gets an HTTP request.

## res.locals
- This response object contains local variables that are scoped to the request. It will be available to the **Frontend's/view's**. Otherwise, this property is identical to app.locals.
- E.G. if you set like this `app.get('*', function(req, res, next){
    res.locals.user = req.user || null;
    next();
})` you can do stuff with `user` in your views whatever you want. Here `user` works as a variable. Check that it will be available for all path as we used `*`