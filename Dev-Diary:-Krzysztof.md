# Short log from 23/11/2020 to 24/11/20.

Over these pas two days we (as a team) were looking into making sure we know how to deploy and test simple apps with the usage of node as a running environment for Java Script and simple testing with Jest.

I found it useful to work in pair with Ben on Tuesday; we both were really making sure to heavily experiment with Jest while working through the now rudimentary Airport challenge. 

I also found it useful to consult and use resources recommended by other colleagues, i.e. Lorna found some very useful and in-depth YouTube video tutorials, you can find them [here](https://www.youtube.com/watch?v=TlB_eWDSMt4&t=1195s) and [here](https://www.youtube.com/watch?v=7r4xVDI2vho).

Going forward, I would like to start working on manipulation of back-end seed app provided to us, and making sure that I sound with the usage of mongodb and explore express module of node a bit further. 

# Short log from 25/11/2020 to 27/11/20.

Over these three days I have mainly stayed with a bunch of backend tasks. I made sure to test both, `user` and `posts` schemas, which is still  work in progress. I still have to create tests for adding posts to specific users. 

In terms of learning, I have learned about the following: 
- How structure of our work will look like, i.e. the app will have a cloud data written in `mongoose`. The app, back end API will be talking to it. Finally, the REACT front end app will be consuming the back end API. 

- Have discussed the testing situation with our overseeing coach Leo; my self learning will be directed towards making sure how to test controllers with `jest`. 

- I practiced and successfully made sure that the sensitive data of users will be encrypted with `crypt` for `JavaScript`. 

### In conclusion
I will make sure that over the weekend I will:
- have a look at some resources on how to test controller components of the back end API,
- explore some REACT introduction materials to make sure that starting on Monday, I will be able t jump into some front end. Especially that these past two days I was working on the back end.

# Short log from 28/11/2020 to 30/11/20.

Over the weekend, as has been mentioned in the previous log, I made sure to look at some basics of REACT. In turn I have created two simple side projects. One of them was my first REACT app, which can be found [here](https://github.com/krzy5zt0f-1/first_react). It is concerned  around introducing basic concepts and making sure to use some native functionality, i.e. `useState`, to make the page dynamic. 
I also did another app that made me practice how to do API requests with REACT, it can be found [here](https://github.com/krzy5zt0f-1/weather_api). This is similar to the last step of thermostat pair-programming challenge. I made it so that you can check weather in a city of your choice on a same page without loadings. 

As for my work on Monday, I paired up with Ben. We successfully hooked up our `FakeBook` front-end app to back-end and made it possible to register new users through it. We are still working and trying to develop feature of being able to log in as an existing user and having the session persist. 

### In conclusion
I will make sure to have a look at this [article](https://www.robinwieruch.de/local-storage-react) before working further through log in functionality. I will also try and use it in my simple weather app I did over the weekend, making sure to deepen my understanding of `localStorage` Hook. 

# Short log from 01/12/2020 to 03/12/20.

These three days were probably the most intensive so far. We have been on track to complete all the basic functionality by Wednesday evening, until we hit a major blockade with regards to our `mongoose` schemas. These were to tangled and nested together and were causing difficulties to link up the database `via` controllers to the front-end of our project. 
That realisation has crushed on us on Wednesday.

Nevertheless, after talking it over in team, having our coach voicing his opinion on it we decided to really focus on simplifying and untangling our schemas. 
It worked out. With simplified and ready to consume back-end API (which we achieved by midday on Thursday), we moved on and recreated the front-end. We managed to complete the basic functionalities of the app within this short time space. 
Our app, albeit basic, can: 
 - Sing up a user,
 - Log in and out the user, making sure that only logged in users can access posts and interact with them.
 - Post a public comment, 
 - Like a public comment,
 - Comment other users' posts. 

This outburst of productivity in the team was really enjoyable. We managed to overcome so many blockers in a day. For example we learned how to retrieve data from `objects saved in `localStorage`. This can be don like so: 
``` const handleSubmit = (evt) => {
      console.log("handleSubmit is fired");
      evt.preventDefault();
      setComment(comment);
      var retrievedObject = localStorage.getItem('user');

       postComment(postOfReqId, JSON.parse(retrievedObject).name, comment);
       refreshPage();
  } 
```

Or we learned how to make sure to style `bootstrap` elements with `css` styles and native `react` options. 
### In conclusion
We have experienced a steep learning curve and went through many blockers. However, this puts us in a position where we made sure we can deliver an MVP model of the project on time. It also massively boosted our confidence for the upcoming final project we will most likely do in the same team 👍 .