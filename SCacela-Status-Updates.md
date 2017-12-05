Status Update 9/15

At first we tried using Android Studio to build our app. However, after discussing the possibility of using alternatives (such as PhoneGap, as Dr. Kim had suggested to Willem, or the React Native framework), we decided to go forward using React Native instead. One major benefit of using React Native is that it will allow our app for Nova Emporium to run on iOS and android instead of only android. I'm happy with this change because I do not own an android, and my experience with React Native has been easy to set up and start using as I did so on my computer yesterday through terminal.

Accompanying React Native is the Expo client, which is a mobile app that allows me to run our app, which we are calling NovaEmp, on my phone. It works by scanning the QR-code that shows up on terminal when I enter the command “npm start” while in the NovaEmp directory. I played around with the initial code on App.js (the file for the app itself), got a feel for working with this setup, and appreciated how straightforward React Native and the Expo client seemed to be.

Two weeks ago, we drew out a storyboard for our app. Since our first page is a simple splash screen, I figured it would be best to try to implement that first by getting an image printed to the screen, but could not get anything to show up on the Expo app (where App.js displays) besides an error screen. The first way I tried to implement this was using document.write(), but then I realized that this function had no document to write to. I’m guessing that this means I’ll have to create associated HTML documents (and CSS documents) so that things like that can display.

Over the weekend, I’d like to explore this and at least get an image running on the app, so that we’ll have established the beginnings of the first page. I’ll update the group with any of my findings, and try to set this project up on GitHub so that version sharing can be done at the click of some buttons or the typing of a few commands. I’m looking forward to doing more through React Native and Expo!

----------------------------------------------------------------------------------------------------------------

Status Update 9/22

I ditched the idea of using HTML for this project in order to get an image to print to the screen for our splash screen, after learning that React Native only requires JS for app development. After reading the tutorial and getting a feel for React Native, I was able to get an image to print to my phone screen using the expo client.

React Native does not involve the use of the JS I've come to know. It is a newer version of JS that includes what are known as ES6 or ES2015+ features.

When we met this week, we decided to number the pages in our storyboard (which is apparently more accurately called a wireframe), and diviid up the work by assigning certain wireframe pages (WFs) to each group member.

Here is what each WF handles:

* WF1 - Splash Screen
* WF2 - Enter Credentials
* WF3 - Public Listings
* WF4 - Your Profile
* WF5 - Item Info
* WF6 - Your Favorites
* WF7 - Your Listings

This set of productions shows which page leads to which according to our wireframe:
* WF1 -> WF2
* WF2 -> WF3
* WF3 -> WF4, WF5
* WF4 -> WF6, WF7
* WF6 -> WF5
* WF7 -> WF5

Willem set out to make WF3, Paco set out to make WF4, and I set out to make WF5. We decided that it would be best for me to ditch the pursuit of making a splash screen (WF1) for now because it is not essential, but the three WFs we are working on are critical to our app's functionality.

I've been reading the React Native website tutorials to try to implement a swipe mechanism for the Item Info page (with pictures you are able to swipe on from right to left, Tinder style), but it required an npm installment that did not work on my terminal. When I entered this command, the console complained about lacking other things necessary for the installment (including other installments, apparently). I've started to realize this week how not straightforward React Native can be.

So I turned to GitHub, and cloned several projects that each included (what seemed like, at least) a basic implementation of a swipe gesture. I figured that working out of a template would be a smart way to go. However, when I entered "npm start" in the terminal whilst within each corresponding clone's directory, I got errors, so there was no way for me to experiment with the code like I wanted to. I figured that maybe these cloned folders were lacking some necessary contents for this command, so I copied the contents of my NovaEmp directory and placed certain default structures (including package.json) into the clone directories, hoping to successfully replace any missing contents, and still managed to get errors from using this command.

I'm still determined to implement that swipe gesture for WF5. I'd like to look into a few more resources before I move on to implement something else.

----------------------------------------------------------------------------------------------------------------

Status Update 9/29

After having had no success running any project cloned from GitHub, Willem shared a link to one project that he was able to run. It was an app that demonstrated Authentication Flow using React Navigation (https://github.com/spencercarli/react-navigation-auth-flow/tree/finished-code). I decided to clone this model and transform it into Wireframe 5, which I've been making good progress toward doing.

We had initially designed Wireframe 5 to consist of a photo carousel (slideshow) at the top of the screen, showing pictures of the item of interest. To see the next picture, we wanted the user to have to swipe a finger from right to left, Tinder-rejection style. I have yet to implement this feature. Instead, I've made use of the <Card> tags present in the project to display the images in a vertical fashion. I chose to use front and back pictures of the "Discrete Mathematics with Ducks" book to set the mood.

I also downloaded XCode, so now I can run this app on a local iOS simulator instead of only being able to run it on iPhone.

Other changes I made were fairly simple (although they took a bit to figure out, with the new ES6 version of JS), including providing a dark blue background color, removing unnecessary labels, and hardcoding some of Wireframe 5's components.

Wireframe 5 is the Item Info page, so it should show pictures of the item, along with the following:

* [Title] by [Seller]
* Description
* Price
* Email
* Phone (optional)
* Location (city/town)

Of course, this page will have to retrieve its values from a database where the information is stored. We are looking into using Firebase to do that. However, for the sake of visualizing and getting a feel for what some sample information might look like, I hardcoded entries for each of these fields.

By the time of the first sprint (W 9/27), I had a simple app whose main screen was a mockup Wireframe 5, and included tabs at the bottom of the screen that linked to a Sign-Out page, which led back to the Sign-In page once the sign-out button was clicked. The Sign-In page will also require database-referencing. Right now, a user doesn't even need to enter any credentials to sign in; they can simply press the sign-in button and get away with it.

After the first sprint, I cloned Willem's branch for Wireframe 3 (Listings page), put that folder in another folder along with another containing the Wireframe 5 app. The plan now is to combine the Wireframe 5 app with the Wireframe 3 app before we get any further.

Since the Wireframe 5 app already contains a few of the features that NovaEmp will need (i.e. authentication, navigation, and Wireframe 5), I plan to include import statements within the Wireframe 5 app, in order to access the work for Wireframe 3. That is, the plan now is to make the Wireframe 5 app the new melting pot of our work.

Along the way, I've faced bouts of difficulty running my project for strange reasons. When I cloned it from the scacela-wf5 branch, I found that it couldn't run because it had an extra folder than it did when I pushed it to GitHub (which I solved by "rm"-ing it in terminal after seeing it mentioned in an error).

I was also getting an error I hadn't seen before that was associated with the tabBarIcon feature in router.js, which prevented the Wireframe app from running. I solved this by commenting out tabBarIcon-inclusive code. I don't recall doing anything that could have caused this, so my guess is that wherever that feature comes from is having issues that I'll have to find a way around if I want to include FontAwesome icons on the bottom tab navigator.

Before going any further and potentially screwing something up, I committed this new central folder (containing the folders for the Wireframe 3 and 5 apps) to GitHub, pushing it to our master branch since it already contains the basic pieces for authentication, navigation, and Wireframes 3 and 5.

The Wireframe 5 app in this commit contains no import statements referencing the Wireframe 3 app yet; both apps should still work independently in this commit.

----------------------------------------------------------------------------------------------------------------

Status Update 10/6

For some reason, a block of code associated with the tabBarIcon was preventing my code from running - even though it ran normally with this code last week. So I commented out the code, at the cost of the fontAwesome icons on the bottom tab bar. It could there is an issue with the tabBarIcon component, which seems to be out of my hands.

After that, the WF5 project was working again. I tried pushing it again to the master branch, but for some reason was unable to with the commands I had used the last time I did. So I instead pushed this project (along with the WF3 project) onto a new branch called wf3-wf5.

We also met as a group with Dr. Kim to discuss our progress.

These are the steps I've listed for pushing in git, annotated according to my current understanding:

PUSH TO REMOTE BRANCH:
* cd [into working directory]
* git init								// initialize a git
* git remote add origin https://github.com/franciscorogel4/TheDirtySandwich.git	 // set origin to your repo
* git checkout -b scacela-wf5				// create a local branch named scacela-wf5
* git fetch					// give local branch knowledge of repo’s data
* git add	 (or git add -f * if any files are ignored)	// add everything to local branch
* git commit -m "message"			// commit the files and write a message
* git checkout scacela-wf5				// switch to local branch
* git push origin scacela-wf5		// push local branch to origin, onto a remote branch


PUSH TO MASTER:
* cd [into working directory]
* git init
* git remote add origin wf5 folder 
* git checkout master
* git fetch
* git add *
* git commit -m "message"
* git push origin master

----------------------------------------------------------------------------------------------------------------

Status Update 10/20

For some reason, I could not get my cloned code to run (which was a problem for a while), so I cloned it again from GitHub and now have a working model again. The package manager takes a lot of time to start, so this trial and error process has been slow and tedious. I've been studying ways to create components, plan to implement a carousel component (slideshow) for wireframe 5.

Status Update 10/27

I had a few goals for this week:

1. Integrate wf3 and wf5 with one another
2. Create a carousel image swiper
3. Use Firebase data instead of hardcoded data in wf5

This week was particularly busy for me, and none of the segments of time I allocated for this project provided me enough time to make any significant progress. I did some testing with my teammates to see how changing the information in Firebase changed our app each time I ran it. Sometimes, the JS bundle would repeatedly build and rebuild itself, preventing me from being able to see the app for a while before this stabilized (if it ever did). I speculate that this could be because someone was editing the Firebase data while I was trying to open the app.

Furthermore, when I tried to open my code at a later time (after a day or so), it would produce errors I have never seen before. This still happens, and it means I have to clone another version from GitHub, and that takes a while now that we have many files in our project versions. It also takes a long time for the react native packager to start (several minutes for each of these processes). All of this wait time has been a major source of frustration and a major impediment to my progress with the times I've tried to work on this.

----------------------------------------------------------------------------------------------------------------

Status Update 11/3

I have been out to accomplish the goal of removing hardcoding from WF 5, so I have rebuilt Wireframe 5 in order to have it better set up to pull data from Firebase. I started this by building it out of a copy of Wireframe 3, and have started tailoring it to the specs of Wireframe 5 (e.g. by making a tab at the bottom that leads to the Profile page instead of having tabs that filter the selection of listings (i.e. Books, Tutoring, Carpooling, Furniture, Roommates). Also, Tutoring and Roommate are two new types of services that we have decided to offer through our app.

I have also been trying to tackle the navigation aspect of our project. Although I can make the app open on any page I want it to, I am having trouble making buttons on each move from page to page. I tried to do this without using the navigation component of react, but realized that the way most react users do this is by using navigation, so it seems to me that conforming to navigation is my best bet on moving past this hurdle as quickly as possible.

----------------------------------------------------------------------------------------------------------------

Status Update 11/11

Our team met a several times this week, and we got some of the most important things done to bring us closer to an MVP. Some of our newly completed user stories are as follows - the user can:

- create a personal account
- create a new listing that is pushed to Firebase
- navigate between screens successfully

Whereas before, our user could only:

- only see listings that were present
- filter their listings search using the search bar, or the tab navigation between books, tutoring, furniture, carpooling, and roommates
- logout

One of the biggest hurdles that we overcame involved the need to restructure our code. Before, we had a Tab Navigator within our Stack Navigator, which made it so that we could not access the other screens that were in our Stack Navigator from our Tab Navigator. It was an issue of encapsulation. After restructuring our code, our Stack Navigators are within our Tab Navigators, so we can navigate between screens no matter where we are. This cleared up a major roadblock for us.

The process of restructuring our code called for me to restructure Wireframe 5 (the Listing Info page). Although the page is basic in appearance, it does much of what it needs to. Although I had started to model WF5 after WF3 (the Listings page), I decided to scrap that because that would include a lot of functionality that WF5 did not call for (e.g. a Tab Navigator, and the involvement of two screens instead of one). I then chose to build WF5 out of the Sign In screen, which was simpler and could be more easily tailored into WF5. 

I used the SignIn button on this copy of the SignIn page (the template I used for WF5) to test whether I could pass an item object and its attributes to the screen (to WF5) upon navigating to it (fro WF3). There is no hardcoding necessary for it anymore, since now an item object (a listing) can be passed from WF3 to WF5 (from the Listings page to the Listing Info page), and its attributes can be retrieved from WF5 and displayed onto the screen (its attributes come from Firebase).

----------------------------------------------------------------------------------------------------------------

Status Update 11/18

This week I implemented a Swiper component onto the Listing Info page. I had first watched a video on how to do this, and it was in Spanish. Luckily I understand Spanish. Unfortunately, this code did not completely work as the images themselves did not display, although three small circles indicating which image (of 3 images I was testing) was being shown were present. So I turned to another example online, on the npm website, and this one worked.

So images can now be shown on the Listing Info page, Tinder style, so that the user swipes left or right to iterate through them. As of right now, the images are hardcoded (their local paths are written in), but we are working on being able to get them from Firebase, where they will be stored. I tries using code to retrieve an image from Firebase, but no such image displayed even though the correct url printed to the console when I used a console.log(). I also tried using the require function (for the source property of the <Image> tag), but I got an error saying that the module could not be resolved.

I am glad to have the Listing Info screen (WF5) displaying the information it should. I have also created a file dedicated to storing the colors used for our app, which now makes changing the scheme of our app as easy as changing a couple variable names instead of having to go on an African safari to change each hex value in all of our files. This should make it easier to develop a good aesthetic and a good UX.

I have also added buttons to the Listing page items that will become the "Add to Favorites" buttons. When these buttons are pressed, they should add the listing of interest to a list of that user's favorite listings, which should be able to be seen from the profile page.

----------------------------------------------------------------------------------------------------------------

Status Update 11/28

Pushed my changes to master branch. Changes included adding ListingInfo, SwipeScreen, ScreenColor, sliderImages (folder), and other mods.

In order to get the project working after cloning it, you must:

* npm install
* npm install react-native-elements
* npm install react-native-swiper

* add node.modules to the project
* add fire.js to customComponents folder in the project


Pushed my changes to master branch. Changes included adding ListingInfo, SwipeScreen, ScreenColor, sliderImages (folder), and other mods.

In order to get the project working after cloning it, you must:

* npm install
* npm install react-native-elements
* npm install react-native-swiper

* add node.modules to the project
* add fire.js to customComponents folder in the project


----------------------------------------------------------------------------------------------------------------

Status Update 12/1

I started developing Favorites functionality that works as follows:
1. Press the empty star favicon on a Listing on the Listing page
2. That listing is pushed to the "favorites" child node of the user "Paco" (hardcoded as "Paco" for now)
3. The listing is retrieved onto a Favorites page (accessible through the Profile page).

I would like for this functionality to also include the following features:
A. The star favicon becomes filled upon being pressed
B. Should also be able to "unfavorite" a listing (along with the star returning being empty). I had been trying to find a way to do this for hours, but all of the variations of removing that I have tried end up removing every favorite listing under that "favorites" child node in Firebase.

Right before the presentation, I pulled Paco's branch to GitHub because he had made progress with Authentication that he wanted to show for the sprint. The latest version of our app now requires a user to be signed in (as opposed to using the app as "Guest" in order to access the Profile page. In my branch, I was working with an app whose structure made it possible for me to access the Profile page even as a "Guest". Since that is no longer possible in the master branch, my next step is to figure out how to tailor my changes to this updated app structure.

We are close to having an MVP. our next steps are to finish that Favorites functionality, and to furnish the functionality that handles the user's listings. After that, it will be time to export our app.
