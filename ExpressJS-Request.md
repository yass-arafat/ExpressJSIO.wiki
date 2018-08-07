### The req object represents the HTTP request and has properties for the request query string, parameters, body, HTTP headers, and so on.

## req.body
- Contains key-value pairs of data submitted in the request body.
- With `req.body.key` you will get the value stored in that key.
- By default, it is undefined, and is populated when you use body-parsing middleware such as body-parser and multer.

## req.params
- We can get **value** of the **property mapped** in the **route** through this. e.g. if the route path is like `/users/:userId/books/:bookId` and requested url is `http://localhost:3000/users/34/books/8989` then `req.params` will return like this `{ "userId": "34", "bookId": "8989" }` and  `req.params.userId` will be `34`
- For more - [Official Doc](https://expressjs.com/en/api.html#req.params)