## Project Creation
- create your project folder say "expressjs"
- open cmd and go to your project folder.
- write `npm init`
- fill the credentials that is requested in cmd shell. You can set **entry point** as `app.js` by default it is `index.js`

***

## Run Project
- open the folder through Code editor
- create file **app.js** in your root directory
- if you try `node app` it will run your project now
- Basically when you try `node app` it will run your code. but you can change it adding/changing **scripts**. e.g- In package.json file in `scripts` object replace default `test` key and value and write ```"start": "node app"```. Now you can run your app with command `npm start` in your terminal.

## Express set up
- install Express through the cmd `npm install --save express`
- In app.js write 
```
const express = require('express');

const app = express();

app.get('/', function(req, res){
req.send('Hello World');
});

app.listen(3000, function(){
console.log('Server started on port 3000...');
});
```

now run `npm start` and you will see message **Server started on port 3000...** in the terminal and go to url [localhost:3000](localhost:3000) you will get **Hello World** in your web page.
