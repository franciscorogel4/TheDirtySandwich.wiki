Welcome to the TheDirtySandwich wiki!

Team members:
* Willem Beeson
* Sam Cacela
* Francisco Rogel

![](http://a.espncdn.com/i/teamlogos/ncaa/500/222.png?w=288)


Nova Emporium is an app that allows users to buy or sell furniture, textbooks, and carpooling services to fellow Villanovans.

Why Nova Emporium?

Have you ever bought anything off of a marketplace app or website and found that the pick up was too far or from questionable sources? We hope to fix that problem by limiting the the marketplace to Villanova students. Most students live in the surrounding areas and our sense of community makes for reliable sources.

Using our intuitive and user-friendly UI, our fellow Wildcats will be well-equipped with another means of demonstrating caritas, veritas, and unitas.

For students who are looking for textbooks, carpooling services, and furniture, this app would really come in handy. These assets are commonly needed in our community, but without an outlet whose purpose was to provide direct access to them, it can be difficult to acquire them. Goods and services are offered from the community through Nova Emporium, an app built by Villanovans for Villanovans.

How is Nova Emporium helpful?

**Textbooks**  

* Students can buy books from the bookstore at full prices, or buy them off of other students who would like a chance to pawn them off for a fellow Villanovan in need. Many textbooks go unopened after a semester of use and we plan to end that. 

**Furniture**

* A common problem for rising seniors is the issue of finding furniture from reliable sources and from close-by. With Nova Emporium, students would have easy access to furniture from fellow students who live minutes away. 

**Carpooling**  

* Another common problem for students concerns ease of transportation. Students who can't afford cars or flew to the area, live off campus, and are far from a train station would be given another option of carpooling with nearby students with cars. For students who live in large apartment complexes or apartment communities this service may be the perfect solution. 

----------------------------------------------------------------------------------------------------------------
Weekly Report 1:
We've drawn out a storyboard for our app.

----------------------------------------------------------------------------------------------------------------
Sam Cacela -- Weekly Report 2:

At first we tried using Android Studio to build our app. However, Dr. Kim suggested that we use the React Native framework instead, which will allow our app, which we’re calling NovaEmp (for Nova Emporium), to run on iOS in addition to android. I'm happy with this change because I do not own an android, and React Native has been easy to use since I set it up on my computer through terminal yesterday.

Accompanying React Native is the Expo client, which is a mobile app that allows me to run NovaEmp on my phone. It works by scanning the QR-code that shows up on terminal when I enter the command “npm start” while in the NovaEmp directory. I played around with the initial code on App.js (the file for the app itself), got a feel for working with this setup, and appreciated how straightforward React Native and the Expo client seemed to be.

Two weeks ago, we drew out a storyboard for our app. Since our first page is a simple splash screen, I figured it would be best to try to implement that first by getting an image printed to the screen, but could not get anything to show up on the Expo app (where App.js displays) besides an error screen. The first way I tried to implement this was using document.write(), but then I realized that this function had no document to write to. I’m guessing that this means I’ll have to create associated HTML documents (and CSS documents) so that things like that can display.

Over the weekend, I’d like to explore this and at least get an image running on the app, so that we’ll have established the beginnings of the first page. I’ll update the group with any of my findings, and try to set this project up on GitHub so that version sharing can be done at the click of some buttons or the typing of a few commands. I’m looking forward to doing more through React Native and Expo!

----------------------------------------------------------------------------------------------------------------
