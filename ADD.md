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