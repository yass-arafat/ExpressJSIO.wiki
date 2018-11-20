## Project Creation
- create your project folder say "expressjs"
- open cmd and go to your project folder.
- write `npm init`
- fill the credentials that is requested in cmd shell. You can set **entry point** as `app.js` by default it is `index.js`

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
res.send('Hello World');
});

app.listen(3000, function(){
console.log('Server started on port 3000...');
});
```

now run `npm start` and you will see message **Server started on port 3000...** in the terminal and go to url [localhost:3000](localhost:3000) you will get **Hello World** in your web page.

##  nodemon setup
- nodemon module will help you not to restart server manually every-time when you change code.
- cmd is `npm install -g nodemon`
- try just `nodemon` instead of `npm start` cmd

##  Installing PUG(view template engine)
- try `npm install --save pug`
- add path variable which is a core module of node `const path = require('path')`
- add pug in app.js. 
```
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'pug');
```
- create a **views** folder to home route where all the views file will be stored.
- to render the from any where just try `response.render('view_page_name')`
- to highlight code as pug syntax install pug language package from Editor's installation section

##  MONGO DB Set up
- Download MongoDB from mongodb.com
- install it to your convenient folder. **remember to uncheck the mongodb compass during installation.**
- In your set up folder create two more folder named **data** and **log** and inside **data** create another one named **db**
- navigate mongodb_setup_folder\bin thorugh cmd line. 
- add some flag. `mongod --directoryperdb --dbpath your_mongodb_folder_location\data\db --logpath your_mongodb_folder_location\log\mongo.log --logappend --install`
- try `net start MongoDB` You will get message like 
```
The MongoDB service is starting.
The MongoDB service was started successfully.
```
- to run mongo shell just write `mongo` and then `show dbs`. It will show you all db list currently you have.
- now you can run the mongo shell cmd to do any operations in your db. Check their official Doc.

##  Install Mongoose
- `npm install --save mongoose`
- add mongoose in app.js. 
```
const mongoose = require('mongoose');
mongoose.connect('mongodb://localhost/db_name');

// If you are using version >= 3.1.0 change your mongo connection file to(other wise you 
// might get a warning regarding to `useNewUrlParser:` key)
// -> mongoose.connect("mongodb://localhost:27017/YourDB", { useNewUrlParser: true })

let db = mongoose.connection;
// for connection check
db.once('open', function(){
console.log('Connected to MongoDB');
});
// Check the DB error
db.on('error', function(err){
console.log(err);
});
```

