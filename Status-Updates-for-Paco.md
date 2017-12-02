Status Update: September 15th, 2017

This week is difficult to some up since we haven't really moved forward as far as programming is concerned. After one of our teammates, Willem, met with Dr.Kim they both concluded that taking an approach that works on IOS and Android would be the best idea. Dr. Kim suggested using PhoneGap and someone else in our class recommended using React Native. After some discussion the team concluded that using React Native would be the best approach for us. 

Unfortunalty, any progress we made with android studio is useless at the moment since we are no longer taking that approach so we are essentially starting from scratch. I spent my week working through tutorials and figuring things out so while I did make some personal progress, I did not learn anything that can be used on our new implementation. A lot of what I did was UI related so it's all about trying to replicate that with html and css, since android uses xml. 

As of yesterday (09/14) we made the decision to work with React Native so for the week we are working to implement what we had already into that. Im no javascript expert so there will be a large learning curve so it might take a week or two for things to really start moving. My goal is to start setting up a home screen and getting different activities up. 

Aside from that, I have been working on familiarizing myself with git and gitflow. Gitflow is what we used at my internship so I think it is best to try to do the same for our senior projects. If we cannot seem to figure that out and work efficiently off it then we might result in simply adding feature branches to a master branch instead of having a master, release, development, feature, and fix branch. 

___________________________________

Status Update: September 22nd, 2017

Hello Again. This week to say the least has been a struggle. I am finding it difficult to learn what I want to learn in the time we have. Jumping from android to react native was a lot bigger of a leap that I though. For one, I spent an entire doing android. Also, my technical skills in regards to wed development have always been lack luster. Earlier this week, we dispersed the tasks and I was given the duty of setting up a login screen. We would like to have users login with a Villanova email or use Facebook authentication but I am struggling on even determining where to begin. Setting up the UI is so much more complicated that I thought. On android, you simply drag what you want and then add some code later. It just works. Something as small as debugging has given me an enormous problem (for future reference I will call this the red screen of death). 

As for as completing my task, it's in the works and I hope to get it done by Wednesday. I am currently working on the UI and later today (09/22) hope to get the the backend started. In regards to the backend, I am clueless on where to even begin. I took databases last year but at the moment that whole idea of it is mind-breaking. I tried to get started and tried following tutorials for a credential screen but it's beyond me. I figured it would be best to take a step back and start with the react native tutorial on their website (https://facebook.github.io/react-native/docs/getting-started.html). I've been working through that tutorial and hope to get enough information out of it to understand the material presented to get the credential tutorials. 

If I get further into the project today and feel it is note worthy I'll update this status update but for now this is what I got. 

___________________________________

Status Update: September 29th, 2017

For this week my goal was to get wireframe 2 done but I ran into many issues that slowed the development process down. Wireframe 2 was consists of the authentication page that would then lead to wireframe 3, the page with the listings. I had a UI template that I was able to make but ran into many issues with the process of navigating between pages. This was by far my biggest problem. And when I say biggest I mean biggest by a mile. It was as if the program just did not want to run and any progress I did make was a step back in another part of the code or something I did not understand. The most difficult part for me was the many different ways that navigation could be handled. In android you simply use an intent with the activity you want to open and that is all. In react native, the process is completely different and something that gave me hell. Just when I thought I found a good tutorial, I had issues with the navigation since one of the methods was deprecated. 

Another problem I had was a "missing token" error on the simulator. This was frustrating because the line that the error was referencing was working before and had not given me problems. Another error that I ran into a lot was issues with wifi. For some reason the iPhone simulator was not working so I had to use my iPhone and this was problematic because in order for that to work the laptop and device needed to be connected to the same device. If you have spotty wifi well too bad. This is fine when you are at school and can simply walk to another building. However, when I am at home, driving to school at 2am is not something I see myself doing to get a project done. 

But if there is something positive out of the week it is that Sam got the screen navigation working on his program. I wish there was better communication in the team so I could have known about this sooner and saved myself a ton of time but that's something for next time. As for now, I'll work off of what he has completed and build in the authentication off that. Before next Friday I really want to get this done and try to even get some user info in.

___________________________________

Status Update: October 6th, 2017

This week, one thing I finished was the authentication of users to create an account for them. This was a pretty big step for us since it will allow for us have a more authentic user experience that is similar to other apps. One thing that is important to note is that dr Kim suggested that we don’t do authentication and just save the data locally. I like this idea, personally, but also think it is important to have and authentication experience and working with w database. Currently, I am thinking that it will be best give the user the option to make an account. If a user wishes to sell an item they will need to make an account and is they wish to browse they can skip the authentication page. I think this is a good balance, giving the user a friendly user experience and also allowing us to gain some skill working with Firebase. 

Other than that I haven’t had much success with other parts of the app. I’ve had large problems with the navigation between pages and get an error when a I press on the sign up problem. The error is a “pop” issue but I have not had any luck on figuring out what that means or what class this is referencing but this has stopped me from navigation between pages upon clicking of the signup button. 

It has been rough getting any real work done this week so I haven’t spent as much time on this as I would have liked. It felt like the short time intervals that I had to work on this were not long enough to debug. 

______________________________________________

Status Update: October 20, 2017

This week, I began working on wireframe 4, the page with the users profile. We didn't really have much for it so I designed one and worked from there. The design wasn't anything too fancy, just a drawing on a post-it note that can act as a reference for now. The Page will have a picture of the user at the top, a short description that can be edited and at the very bottom we will display two navigation tabs that will link to a favorites page or a current listings page. If they do not have a picture, the icon will simply show their initials i.e. (FR). Also, I had issues with finding the correct information to display here. It would be unnecessary to include too many details for the sake of simply doing so. Realistically, the only information required would be their name, location, and contact info. It might be worth discussing with the team if this page is really necessary or if we should consider adding more to it so it can have more substance, or change the current layout.

After creating the layout, I then worked on implementing the wireframe in react native. I had some minor issues with the layout of things since the margins were all relative to each other and I did not know how it would react with other phones since the densities would be different. When I tried to starting using user data, I started researching the process of querying info from the database. A lot of time was spent researching and watching google firebase videos since this is something that I am completely new to. The data is saved in a JSON file which is different than what we learned in databases last year. Lastly, I ran into this weird issue where every time I would change the name of the reference, a new "column" would be created with the same info. The only way to fix this was to manually deleted the data online, which was somewhat annoying but not the end of the world. 

______________________________________________

Status Update: October 28, 2017

This week the goal was to finish the profile wireframe and then also figure out the routing issues that we have been having. The routing issues we've been having only occur sometimes which makes the debugging very difficult. We think it may have to do with firebase and the changes not being consistent.

The goal for this upcoming week is: 

. Have something with actual data and images
. All routing issues figured out
. An app closer to the MVP

______________________________________________

Status Update: November 04, 2017

This week was sprint week, making it one of the more stressful ones. Naturally, I (and the rest of the team) wanted to get a significant amount of work done so that we can demonstrate and demo but our timing was way off and we didn't get everything we wanted to get done. We were able to show off the new features like the authentication, search, and firebase utilization but not the "cooler" stuff we wanted to get to. It would have been nice to show a better user experience like navigation between screens and the favoriting of an item but I didn't get around to that. 

Furthermore, the last two days I have been working on the navigation for the app and for some reason I am getting a "function not defined error" which doesn't make sense since it only appears for when I add two different routes to a screen. This problem doesn't occur when only one route exist, which can get frustrating since a page needs to lead to multiple screens in several wireframes. I have a feeling this issue is because of the binding of the functions but I am not 100% sure.

For this next week, I would really like to start gaining speed and get an MVP more attainable. We obviously cannot do all this in one week but I think this week can be used as a momentum booster to start picking up speed. At the moment, our app is sort of on track but not where we need to be. To start reaching our goal, I am going to start making more progress with the profile page that contains the user information, along with their favorites and listings. This can only be done though once we gain a better understanding of how to use our database. At the moment everything is working via trial and error, which has proved to be very time consuming. 

______________________________________________

Status Update: November 11, 2017

This has been a very good week for our team. We got a lot done and finally have something closer to our MVP. It sucked not having something fully "demoable" during our last sprint review so we really took time over the weekend and week to put a lot of hours in. Currently, a user can create an account, go to the main screen, navigate between the different tabs (books, carpooling, furniture...), create a new listing, go to their profile page, and logout. Its actually a pretty cool experience for me and I imagine for the rest of the team as well. I worked on rebuilding our navigation and also started figuring out all the authentication stuff. In this regard, firebase has been extremely helpful. The next step for me is to finalize the authentication stuff like the smaller cases and make the user sign up experience better and intuitive. After that, I hope to start working on the listing and favorites page with Willem and Sam. I don't know when that will get completed but once that is done, we should be inches away from our MVP. Oh and another thing, I looked into adding a star to the listing so it can be favorited but I ran into some issues with placement. It's hard to tell how long it will take but hopefully I can get that in before next Friday. That's about it though. If I think of anything else, I will add it to the wiki. 

______________________________________________

Status Update: November 18th, 2017

This last week was a very good week for us. We are getting one step closer to the MVP and the app is starting to come together nicely. I work on more authentication stuff and making sure that things flow in a more intuitive way to enhance the user experience. I added more functionality to the forgot password page, made the sign in only accessible to those actually have an account (prior to that the sign in button navigated you to the main page without checking the database to see if you were logged in ), worked on the settings page, added the delete account page, added a reset password page, and a logout page. My biggest problems here were with the database reauthentication method to delete a users account. I was having issues with how to properly call it and it turned out being some wierd javascript thing that I didn't know about. Lastly, I also added the functionality for a user to use the app as a guest. I simply disabled the profile and create a listing buttons for those who do not have an account. When they try to click on the profile button I prompt them to make an account or continue as guest. 

______________________________________________

Status Update: December 1st, 2017

This last week was a pretty good week for us. We are getting closer and closer to the mvp. We need to add a "Favorites" and "my Listings" buttons, edit listing page, and a few more things. While these are important features they might not be worth the trouble if time is an issue for us. If we don't make enough progress we might consider removing them. On the bright side of things, we made a lot of progress with using firebase and pulling from there to display things. That was causing us the most issues so now that we figured that out we should be able to make more progress. For this week, I am going to work on finishing the "My Listings" page that shows the users listings and I will try to get to the edit listings page. If we run into any issues I think I will prioritize the "My Listings" page since that was a key feature that we wanted from the beginning. Because we are going to we might not implement an edit listing functionality, the editing will need to happen manually on our firebase website. 