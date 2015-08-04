##Objective:##

Juxt is an app that lets people see progress and change visually in their life.

##Audience:##

The target userbase of this app will first be hobbyists, as they make projects in their freetime and need a platform and utility to share their projects to other easily.
Afterwards, I will probably branch out to other users since the app can be used for pretty much anything. For example, many people take pictures of their house being remodeled, so they can see the change over time. 

##Technical:##

**External Services:**
The app will most likely use Parse as a backend and other Cocoapods as needed:
   * TPKeyboardAvoiding
   * FBSDK
   * Realm
   * Parse Facebook Utils
   * Fabric
   * FlatUIKit

**Screens:**

Landing (after MVP):
   * The user will be greeted with a facebook, twitter, and email signin. However, they can also choose to not sign up/in and simply have a private account.
   * The screen will also provide information on why signing up is beneficial.
 
Home / Feed:
   * The user can see all of their projects here, with the starting date.
   * They can also see a slide view of all of the images associated with the project.
   * (After MVP) The user will be able to view other people's projects, and a profile image as well as the user's name will be on each project.
   * The first time a person enters the home screen, they will be prompted to add a new Juxt. They can either click the created button or the button on the top-right. (Will probably find some better way to limit choice here)
   * On the navbar, there will be a search function where people can search for keywords inside each project.

Profile:
   * The user can see all of their own Juxts, and they are able to see the number of followers they have. It will have their full name as well as a small tagline.
   * The user can click on the other person's profile image to follow them.
   * (After MVP) The user will be able to sort their own Juxts by time ascending or descending.

Juxt:
   * Inside a Juxt, a user will learn when it was started, who it was by, and a short description.
   * Below, there will be a "timeline" of photos ordered by most recent. The photos will be accompanied by a short caption. For the person who made the Juxt, there will be an add icon at the top-right where you can add a photo to the Juxt. 
   * One of the main features, the side by side image to share to Facebook/Twitter, can be "activated" using a Compare button where they can choose any two images to merge/compare.

Add Juxt:
   * Lets the user add a description and take their first picture of their project.

MVP:
   * No login
   * Be able to make a Juxt, add to a Juxt, and post a merged image of before and after to Facebook.
   * Be able to sort through your own Juxts.

**Views, View Controllers, and Other Swift Classes:**

   * JXTLandingViewController
   * JXTCreateAccountViewController
   * JXTHomeTableViewController
   * JXTProfileViewController
   * JXTJuxtViewController
   * JXTAddJuxtViewController
   * JXTImageTakerViewController

   * JXTLoginHelper ?
   * JXTParseHelper
   * Misc. Categories

**Data Models:**
   
User (Parse generated)

Juxt
   * (After MVP) fromUser
   * createdAt
Photo (inside a Juxt)
   * fromJuxt -> Juxt
   * title : String 
   * description ? : String
   * createdAt : Date
(After MVP) 

##Experience:##



##MVP Milestones:##
1. Week 4:
   * ~~Finish Parse data models and have a brief Sketch of the storyboard. --> 1 day~~
   * ~~Finalize any ideas that I may think of. --> 1 day?~~
   * ~~Setup all the storyboard scenes and create the necessary classes to connect them. --> 2-3 days~~
   * ~~Be able to upload photos and Juxts~~
2. Week 5:
   * ~~Home screen working --> 2 days~~
   * ~~Individual Juxt screen working --> 1 day~~
   * ~~Comparing images --> 1-2 days?~~
   * ~~Allow the user to see full screen images in the Juxt screen by tapping on them~~
   * ~~Photo stitching --> 2 days~~
   * **MVP finished** (test with users)
3. Week 6:
   * ~~Add Photo-add feature into the Juxt creation process~~
   * ~~Add login, signup, and allow users to look at other people's Juxts --> 3 days~~
   * ~~Test with users~~
   * ~~Facebook sharing~~
4. Week 7:
   * SHIP TO TEST FLIGHT ASAP, POST ON FORUMS
   * ~~Change compare view to what Jordan suggested, then test with users --> 1 day~~
   * ~~Fix Juxt model so that it loads in the beginning, and tie each Juxt's photos to the Juxt itself --> 1-2 hours~~
   * ~~View Will Appear to load Juxts w/ pictures again --> 1 hour?~~
   * Facebook share / save to camera roll --> 30 minutes?
   * Fix scrollview so that you can click on it to move to the Juxt View --> <1 hour
   * Twitter sharing --> 2 days
   * Horizontal image edge case ?
   * Time lapse video from photos? --> 1 - 2 days
5. Week 8:
   * No more major changes, just polish + ship
   * Website: (very simple) landing page --> 1 day

MVP should take around 1.5 weeks, the app should be finished in the remaining 4.5 weeks.


##VERSION 2##

##Objective:##

YUDA is an app that allows pet-owners to share tips, create groups, and interact with the community.

##Audience:##

The audience of this app will be pet-owners who want personalized advice from other pet-owners. For example, dog-owners will watch videos, pictures, and read tips about dog tips, and cat-owners will view cat tips respectively. My inspiration for this comes from Pinterest and Trusper, both targeting tips for a certain group. Pinterest already contains a category for women's beauty, dog health, and more, but since Trusper focused on one specific group and build a community around it, their userbase is now very large.
Pinterest has a pretty popular "Pet Health" category, but when it comes to pets, there are so many topics to cover. My app will be a hub where anyone can post any tip related to pets, allowing them to educate themselves and the community.

##Technical:##

**External Services:**
The app will most likely use Parse as a backend and other Cocoapods as needed:
   * TPKeyboardAvoiding
   * FBSDK
   * Parse Facebook Utils
   * Chameleon

**Screens:**
Home/Dashboard:

   * Here, users will be able to explore posts from the community by date, popularity, and (hopefully) specificity (based on the posts the users have liked before).
   * Users will be able to post their tips in this screen.
   * Users can scroll up and down to view small snippets of content. Clicking on the snippets will reveal the full content on another screen.

Add Content:

   * Here, users will be able to add images and videos into their text to explain their tips thoroughly.
   * The add image/video will be linked together where users can hold the capture image button to start recording a video. 

Profile:

   * Users can view their own posts, groups, and friends. 
   * The profile will also be able to take a profile picture and set an image banner.

Search:
   
   * This screen allows users to search in specificity. 
   * Results of the search will be listed in a collection view similar to the dashboard where users will be able to view the contents of the post on tap.

Messaging (after MVP):
  
   * People will be able to post questions and answers on specific categories. 

MVP:
   * Dashboard
   * Friends
   * Profiles
   * Searching posts
   * Add image and text posts

**Views, View Controllers, and Other Swift Classes:**

   * YDALoginViewController (custom ParseUI)
   * YDACreateAccountViewController (custom ParseUI)
   * YDADashboardViewController
   * YDAProfileViewController
   * YDAMessageViewController

   * YDALoginHelper ?
   * YDAParseHelper
   * Misc. Categories

**Data Models:**
   
User (Parse generated)

Activity (Following Anypic tutorial to add friend system)

Post

   * FromUser : User
   * Content : PFFile ?? (find out how to save text, image, or video)

Like -> Post

   * FromUser : User
   * ToPost : Post

Like -> Comment

   * FromUser : User
   * ToComment : Post

Comment

   * FromUser : User
   * ToPost : Post
   * Content : String

Flag

   * FromUser : User
   * ToPost : Post

##Experience:##

John Doe opens up the app for the first time, greeted by a login screen that allows them to login through Facebook, Twitter, or a custom account. He then enters the dashboard where he can view posts sorted by popularity, date, or specificity. He scrolls through the dashboard, looking at all the interesting posts. Suddenly, he remembers how his dog loved one kind of food! He quickly taps on the post button and submits a post showing a picture of the dog food as well as a brief explanation. With a quick activity wheel, John is sent back to the dashboard, where he can view his new post. Waves of elation flow through his system as people start to comment and like his post. Comments like "OMG! My dog is in love with me now after giving him this food." make John a happy person. He then checks the topics section where he is able to post questions and answers for other people. 

##MVP Milestones:##

1. Week 4:
   * Add login feature (with Facebook and(?) Twitter integration) --> 1 day
   * Finish Parse data models and have a brief Sketch of the storyboard. --> 1 day
   * Finalize any ideas that I may think of. --> 1 day?
   * Setup all the storyboard scenes and create the necessary classes to connect them. --> 2-3 days
   * Finish a "tutorial" for a new user (scrolling slide view in the login screen?) --> 2-3 days
2. Week 5:
   * Finish UI & logic of all scenes -- Immediately test UX flow with 5 users. --> 3-4 days
   * Dashboard --> 2 days
   * Add feature for users to post tips --> 2 days
   * User profiles --> 1-2 days
   * Get started on camera, video, and text media upload --> 1 day
   * **MVP finished**
3. Week 6:
   * Adding friends and creating groups --> 5 days
   * Finish post media features --> 1 day
   * 
4. Week 7:
   * Topics / Messaging / Q&A feature --> 5 days
   * Polish --> 1-2 days
5. Week 8:
   * No more major changes, just polish + ship
   * Website: (very simple) landing page --> 1 day

MVP should take around 1.5 weeks, the app should be finished in the remaining 4.5 weeks.




##Objective:##

YUDA is an app that provides an on-the-go social platform for pets, pet-owners, and pet-lovers to interact with each other.

##Audience:##

The general target audience would be anyone who has a pet. Since many features include having "playdates" with other pets, dogs are implicitly the main focus group. Cats and other animals can play with each other, but it is less common. There aren't any other restrictions on who the app is targeting.
Many people love their pets a lot (as I can tell from firsthand experience). Many people have already set up Instagrams and even Facebooks for their pets. A lot of pet owners take so many pictures, yet they have no where to upload them. The front page of Reddit is filled with dog/cat pictures every day. The first way people will use this app is as a social networking app where users can submit pictures, text (informational/casual), and short video clips of their animals. A like system will drive users to use the app more often and generate more content.
Another feature the app will have is a search of nearby pets. For example, if your dog doesn't have enough people to play with, a builtin messaging feature to nearby "pets" would create new connections and friendships.

##Technical:##

**External Services:**
The app will most likely use Parse as a backend, MapKit (or some Cocoapod alternative), and other Cocoapods that fit my needs.

**Screens:**
The first page will be a landing page where a user sees the logo as well as a login/create account button. They can choose to login or create an account. After that, the user will go to their dashboard. If it's a first time user, they will be prompted to make a profile for one of their pets. Otherwise, they will see a feed of pet "friends" and their posts. 
As part of the tab bar view controller, there will be a Find Friends tab where people can search using a map/collection view for pets in their neighborhood. Clicking on one of the pet icons, they will be able to view the profile of the specified pet.
In the profile, users can Add Friend, message, or view posts (other features can be added after MVP).
Another part of the tab bar controller will be a "Pets" page where a user can view their own pets and their respective profile. The dashboard will be a collection of posts of pet friends of all of your own pets ordered by date posted.
When a user posts, they will be able to choose what type of media they create, and they will be able to tag their pets. For example, if their picture/video contains many pets, they will be able to choose tags of their pets.
People will also be able to modify their pets to add ownership to other users.

MVP:
   * Dashboard
   * Friends
   * Map (limited function, just show people near you)
   * Add and look at pet profiles

**Views, View Controllers, and Other Swift Classes:**

   * YDALoginViewController 
   * YDACreateAccountViewController
   * YDADashboardViewController
   * YDAProfileViewController
   * YDAPetsViewController
   * YDAFindFriendsViewController
   * YDAMessageViewController

   * YDALoginHelper ?
   * YDAParseHelper
   * Misc. Categories

**Data Models:**
   
User

   * Pets : Array[Pet]
   * (Profile that links to Facebook profile)

Pet

   * Friends : Array[Pet]
   * Name : String
   * Owners : Array[User]
   * Location : Geopoint (how am I going to get this? one person may have many pets in different locations)
           Note: I might switch this to find other pet owners, but that kinda defeats the purpose. Another workaround would be setting where the pet "lives" in the profile, using current location/address.

Post

   * FromPets : Array[Pet]
   * Content : PFFile ?? (find out how to save text, image, or video)

Like -> Post

   * FromPet : Pet
   * ToPost : Post

Like -> Comment

   * FromPet : Pet
   * ToComment : Post

Comment

   * FromPet : Pet
   * ToPost : Post
   * Content : String

Flag

   * FromPet : Pet
   * ToPost : Post

##Experience:##

The user will first be greeted by a dashboard of all pets and their posts. As the user gets more and more friends, the dashboard will be more and more personalized with pets of people they know, etc. (There will be a Friends and All tab in the view controller). Just like browsing social media, the user will be attracted to cute, funny, or even informational content. Content will be like: how to train your pet to sit, your pet's new favorite food, or just a selfie pic. They'll be drawn to adding their own content, be it an existing image or some media they will take in the app itself. They will feel satisfied after people like and comment on their images, and this mutual satisfaction will make people yearn to use the app more. The app will have a similar look and feel with Facebook, Instagram, and other social media apps, but it will be especially tailored to pets.

##MVP Milestones:##

1. Week 4:
   * Add login feature (with Facebook and(?) Twitter integration) --> 1 day
   * Finish Parse data models and have a brief Sketch of the storyboard. --> 1 day
   * Finalize any ideas that I may think of. --> 1 day?
   * Setup all the storyboard scenes and create the necessary classes to connect them. --> 2-3 days
   * Finish a "tutorial" for a new user (scrolling slide view in the login screen?) --> 2-3 days
2. Week 5:
   * Finish UI & logic of all scenes -- Immediately test UX flow with 5 users. --> 3-4 days
   * Add the friend feature and have the user be able to add profiles to their pets --> 1 day
   * Add feature for users to post images (other media later)
   * Pet profiles
   * Add feature that gets user location & start building map
   * Get started on camera, video, and text media upload --> 1 day
   * **MVP finished**
3. Week 6:
   * Finish Dashboard: All and Friends --> 2 days
   * Finish post media features --> 1 day
   * Create the map & put custom icons on existing pet owners --> 2 days
   * Create a collection view that shows --> 2 days (along with map)
4. Week 7:
   * Messaging feature --> 3-4 days
   * Get location & be able to see the profile from the map. --> 2 days
   * Polish --> 1-2 days
5. Week 8:
   * No more major changes, just polish + ship
   * Website: (very simple) landing page --> 1 day

MVP should take around 1.5 weeks, the app should be finished in the remaining 4.5 weeks.