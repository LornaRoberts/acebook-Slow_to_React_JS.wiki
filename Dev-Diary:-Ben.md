Things to learn:

Write and run some code in Node.js
* Looked at setting up the seed app as a group.


I can write a simple test using Node.js and Jest
* Completed the the FizzBuzz app in Node using TDD
* used the objects in the Airport challenge to test mocking in Jest.
** We came up against challenges in our understanding of what we were trying to mock.  We were trying to apply to much of what we had learned from Ruby whereas JS seems happy for us to create mock objects rather than trying to mock a class (particularly around properties).  We can mock methods or functions and demonstrated this by mocking the random number used in the weather using spyOn.  The take away was definitely to work our what you need to mock carefully and see if there are simpler ways of replacing the thing you are trying to mock

Additional:
For this project I feel that I need a full understanding of the M.E.R.N architecture and have found this to be very useful:

https://levelup.gitconnected.com/a-complete-guide-build-a-scalable-3-tier-architecture-with-mern-stack-es6-ca129d7df805

Day 3-4:

Spent time working out how the MERN stack was applied to the seed app and what we would need to change to make it work.  Used the react docs to understand the next steps after creating the basic react app for the front end.  We decided to have this in a separate repo and treat it as something that can consume the Acebook API.  We later had this confirmed as a good industry practice way to go.  We also added in react-bootstrap and learned how to implement that to give is a very quick way to make nice looking components.

https://reactjs.org/docs/

Day 5:


Week 2

Started building the app in pairs and got quite far on Monday and Tuesday.  We learnt about react-router and got that working.

On the Wednesday morning we were looking at how to list the comments components inside the posts.  We really struggled due to the sub-document issue in mongo db not letting us save.  We spoke to Leo and decided to change the DB schema's we had used to refer to each other rather than embed them as sub-documents.  This was easier to understand, as it worked like SQL table joins with 1-to-many relationships.  It also made the code much simpler and in hindsight it should have been a code smell that it was so complex to code.  It was difficult to realise this as so much was new to us that, we didn't know what was and wasn't complex.

On Thursday we got together at 8am and spend 13 hours rewriting and adding to the code.  We struggled with a few react concepts like props and nesting components but eventually we got it figured out enough to work.  However we made some fundamental design mistakes which again made progress slower than it could have been.

We did make good decisions from the start, such as agreeing the use of branches and doing all of our work in pairs.  We met up frequently to do mob on problems and to merge PR's if we thought there could be conflicts.  We showed great teamwork throughout and were able to cope well with differences of opinion.



## Lessons Learned

1. Planning - get things like DB structure agreed early on.  Do some tests, how easy is the code?  Complexity here is a code smell.
2. Planning - do drawings early so everyone is on the same 'page' and you can draw boxes to easily identify react components
3. Planning - agree the file structure, where are tests going, folders for 'pages' and a folder for shared components.
4. Planning - agree the dev style you are going to use for the react component.  Should that be classes?  Where does the render go? etc
5. Do TDD (with Jest and !
6. Write nice small user stories all the way through - don't rely on 1 liner cards in trello.
7. Create page components that do any work where the result will need to be passed in props to the child components.
8. Small, short lived feature branches and lots of PR's worked well.
9. Keep it simple and build up from there.  Make it work, then refactor.
10. I think the routes page should have gone to 'page template' type components that held child components (would have solved our nav bar refresh issue).  See comment about props too.
11. Be conscious of old data in the DB that could be causing problems with newer code.
12. Set up a staging environment so testing is not all local (should help but not eliminate the above)
13. If using API's - USE SWAGGER to document them.  Makes documenting and defining the body so much easier.




