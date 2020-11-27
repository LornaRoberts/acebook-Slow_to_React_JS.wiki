# Day 1 - 23rd Oct 2020

I have never used React before and only used NodeJS last night for the first time and that was in an unsuccessful attempt to hook up the Twilio app to my Takeaway Challenge App. 

My goals for today were to hit the 2 learning outcomes:
1. Write and run some node code.
2. Write and run a simple test in nodeJS and Jest.

After planning our initial strategy and downloading Node, npm and MongoDB, we broke off individually to learn the above. Our intention is to be able to code FizzBuzz and the Airport Challenge using NodeJS tomorrow.

To learn these skills, I decided to try watching an hour long YouTube tutorial in each subject- NodeJS and testing using Jest. I selected the videos because of their view counts and the reputation of the presenter.

### Video 1 - https://www.youtube.com/watch?v=TlB_eWDSMt4&t=1195s 'NodeJS Tutorial for Beginners: Learn Node in 1 Hour'
This video laid out the advantages of using NodeJS- for agile development, scalability, speed, use of JavaScript, consistent codebase and access to libraries. It also explained that NodeJS isn't suitable for CPU-intensive apps. 

The course explained that instead of a browser window, NodeJS has 'global' scope and certain functions such as setTimeout() and clearInterval() are global. However, a variable or function is scoped only to the file it is declared in.  

Linked to this is the concepts of splitting code up into modules, which are like small building blocks. Each file in your app is a module. As each file has private scope, you need to explicitly export functions and variables to make them public and accessible elsewhere in your code.

To create a module, you save a file with a '.js' ending. Inside, you need to export it by placing, at the bottom of the file page, 'module.exports = _name of function_' Not everything requires exporting.  To load a module, you require a module by adding at the top of the page, 'require('./modulename')'. Each module is wrapped by an invisible function so it can be executed.

There is also a library of modules you can import that help with certain tasks, like Ruby gems. The Path module helps with viewing file paths. The os module helps you access information about the operating system of your computer. The files module lets you manipulate files. Events lets you set listeners and emitters for certain events.  Lastly, the http module helps you create networking apps. However, the video immediately goes on to say to use Express instead. 


### Video 2- https://www.youtube.com/watch?v=7r4xVDI2vho 'Jest Crash Course - Unit Testing in JavaScript'
After setting up Jest locally, this tutorial took me through a series of small tests using Jest and I felt more confident in trying to use it by the end. It is very similar to Rspec and Jasmine. 

Jest has a list of 'matchers' which are ways of testing your code hits certain requirements. These can be as simple as '.toBe()' where you are seeking to match a string or '.toEqual()' where you want to match an array or object. Or you can check if assertions are called when trying to run asynchronous data such as with an Axios request. 

You can also have code run before either each test or before all the tests and likewise after each, or after the whole batch, using the 'beforeEach/beforeAll' and 'AfterEach/AfterAll' functions. 

Lastly, it's possible to use 'npm testwatch' to run your tests alongside coding so the moment your code begins to fail a test, you're alerted through the terminal.

## Outcome
I now feel a bit more prepared to tackle the coding challenges tomorrow. In particular, Jest seems reasonably straightforward if I can get it running. What I do want to research next is Express for the backend of our project as I feel both the airport and FizzBuzz challenges are only frontend and node is really all about the backend. 

# Day 2 24/11/20

Today, my main focus was on learning from the video https://www.youtube.com/watch?v=vjf774RKrLc 'Build A Restful Api With Node.js Express & MongoDB | Rest Api Tutorial' by Dev Ed. 

This video took you step by step through building a very basic CRUD app's backend. It introduced the concept of Middleware such as your routes, connecting to your database in mongoDB using Mongoose, getting a list of posts, updating posts, adding posts and deleting posts.  It also introduced the use of Postman as a way of testing your connection to your API via your get/post/patch/delete routes. 

In the directories for the folders there were the following files:

./models - this contains Post.js which holds the schema or rules for sending information using the post format. 
./routes- this contains posts.js which holds all the routes to and from the database
app.js- the controller with middleware, the connection to the database and the server start up. 

## Outcome
I feel more ready to get going with the team challenge now, as I feel I have a framework I can hang the tasks on. I feel I could know more about mongoDB so that will be my next self-learning task.
 
# Day 3 25th Nov 2020
Today has been split into 3 key parts.

### MERN stack architecture
Leo, the coaching assistant, went through the basics of MERN 3 tier architecture with us. 

![3 tier architecture diagram](https://aspblogs.blob.core.windows.net/media/fredriknormen/WindowsLiveWriter/UsingWebServicesina3tierarchitecture_134F6/3tier_2.jpg)

### mongoDB
I watched a couple of videos on Youtube about mongoDB, what it is and why you use it. https://www.youtube.com/watch?v=9JSG7Na2S4M and https://www.youtube.com/watch?v=9JZJsChpwKs 

I discovered that mongoDB is an example of nosql which stands for Not Only SQL. It stores data in flexible JSON like objects rather than table s with rows and columns. It is apparently great for scalability. If you want to test it, you would use Mocha. 

It's actually a collection of documents and while a 'collection' is similar to a table, it's not quite the same. 
If I had a traditional relational database, I would have 2 tables one for authors and one for books.
However, using mongoDB, I would just have one collection and nest one set of data inside the other:

author {
         id:
         name:
         books:{
                book 1 {
                         title:
                         publisher:
                         year:
                        },
                book 2 {
                         title:
                         publisher:
                         year:
                        },
          location:
          awards:
          } 

This layout above is called a schema and it's possible to have 2 schemas in a models file.

### Deleting a post
The team got together to attempt our first feature- deleting a post- and did it through mobbing. Krzysztof was the driver and we all chipped in ideas. One of the key issues was how to define our user id parameter using the code examples already given to us vs the code we were finding online. In the end, Melissa found the usable code and it was successfully implemented. 

## Outcome
We had a 'Communities of Interest' meeting in the late afternoon and discovered that out of another 2 groups working on React/JS, we were neither the slowest nor the most advanced. I feel that we would agree that our process of taking time to learn a bit about Express and node before working on the code base was sensible and that we can slowly start implementing features now.

# Day 4 27th November 2020
Pairing with Krzysztof today on the back end. After stand up, we had a couple of open tickets that we wanted to complete. We wanted the posts to show in descending date order, we wanted to add a date to the post and also wanted allow the post to show new lines where they've originally been entered in the text field.

We had a couple of questions about the database and asked Leo for some background info. In the process, we discovered that each of our separate local machines is saving to a local database so we need to create an external mongoDB database for us all to connect to together. We need to hide our login credentials in the .env file which we can access through the dotenv module in node.

We managed to sort the date using .sort() at the end of the incoming data string. 
The date was a simple case of adding Posts.date to the handlebars file.

The most challenging was trying to find out how to get the line breaks to be read back in the html. Krzysztof solved this by using:
```
style="white-space: break-spaces"
```      

### Outcome
My next step is to gain more knowledge of the front end that Ben and Melissa have begun in React. I will achieve this through mixing up the pairing partners and taking my turn on the front end.

        
       