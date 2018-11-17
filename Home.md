# Tour
### This is the wiki. It provides the team with extra information about the branches, file structure, development process, app goals, libraries to be used, and much more!

We are using two branches: master, and practice.  
### Master
The master branch contains our functioning and groomed code.  It is where the finished product will reside.  In order to push to the master, a pull request must be sent from the practice branch and at least one other collaborator must review it.  There should only be a handful of pushes to the master over the duration of the project.
#### Master Branch File Structure
```
├── assets
|  ├── css
|     └── style.css
|     └── Possibly other CSS files for organization
|  ├── img
|     └── Any images used
|  └── javascript
|     └── main.js
|     └── Possibly other CSS files for organization
└── index.html
```
Note: The file structure of our master branch might end up looking more like our practice branch, see below.
### Practice
The practice branch is where we will work on our code before pushing it to the master.  In this branch, each group member has their own folder that is to be used for creating code for the project.  This seems to be a good way to ensure that we don't step on each other's feet when coding but it might not be necessary.  Let's try it out and see if we like it or not.

Inside of each group members directory will be the same file structure as in the master.
#### Practice Branch File Structure
```
├── assets
|  ├── css
|     └── style.css
|     └── Possibly other CSS files for organization
|  ├── img
|     └── Any images used
|  └── javascript
|     └── main.js
|     └── Possibly other CSS files for organization
└── index.html

├── Charles
|  ├── assets
|    ├── css
|       └── style.css
|       └── Possibly other CSS files for organization
|    ├── img
|       └── Any images used
|    └── javascript
|       └── main.js
|       └── Possibly other CSS files for organization
|  └── index.html

├── Dolores
|  ├── assets
|    ├── css
|       └── style.css
|       └── Possibly other CSS files for organization
|    ├── img
|       └── Any images used
|    └── javascript
|       └── main.js
|       └── Possibly other CSS files for organization
|  └── index.html

├── Kasey
|  ├── assets
|    ├── css
|       └── style.css
|       └── Possibly other CSS files for organization
|    ├── img
|       └── Any images used
|    └── javascript
|       └── main.js
|       └── Possibly other CSS files for organization
|  └── index.html

├── Avery
|  ├── assets
|    ├── css
|       └── style.css
|       └── Possibly other CSS files for organization
|    ├── img
|       └── Any images used
|    └── javascript
|       └── main.js
|       └── Possibly other CSS files for organization
|  └── index.html

├── Lidia
|  ├── assets
|    ├── css
|       └── style.css
|       └── Possibly other CSS files for organization
|    ├── img
|       └── Any images used
|    └── javascript
|       └── main.js
|       └── Possibly other CSS files for organization
|  └── index.html
```
#### Note: I have no idea if this file structure is a good idea, but let's try it out.  If we find it to be annoying, we can scrap it and find a different way that works.
Before editing files, it is crucial to pull from the master into the practice file. After doing this, edit the file until  it is ready to be pushed to the master.  Pushing to the master should be done frequently enough that we have several versions of our working code.  

In order to push to the master, a pull request must be created. This can be done by clicking on the pull requests tab, clicking on the 'New Pull Request' button, selecting the practice branch, and clicking 'Create New Pull Request'.

The idea is to have a lot of small commits in the practice branch, and maybe even sub branches from practice for more experimental purposes. 

#### Remember: the goal is to become comfortable with the Github flow, and to utilize it fully to allow us collaborate as a group more easily.

***

# Our Goals:

## Neccessities to be developed
Search function - will include a search button with the information to unput before clicking on this button:

write dates and time (can use a Calendar for that)
suggest options that the customer can click and later safe in his account for the system to remember his priorities for future travels such as can pick outdoors, art, restaurants, etc -will be suggested a click box to identify the user's location for destination estimates and suggestions for public transportation/uber ets) -input for budget
## Non-essentials but great additions
Signup and login -Save searches -Rate shops, hotels, and events -Giving user suggestions based on other user's with similar interests -Provide time it will take the user to get to a chosen area based on location of activity and mode of tranportation (bus, taxi, uber, walking, etc.) -Providing incentives for customer's to rate businesses -Allow communicataion between users -Provide safety ratings based on the location &/or time of day for that location -"Is this location child friendly?" -Provide user information about PET FRIENDLY locations

If the customer makes a reservation through the app, the confirmation will be stored automatically for easy customer reference
User Stories:
As a user, I want to be able to type search terms and given relevant and quality results that are nearby I want to be able to set filters to narrow my search via Location, distance(miles), dates and category I want to be able to have the option to search on a map for results or be given a list

### Additional Javascript Library to use:
#### gmaps - _https://hpneo.github.io/gmaps/_  
This is a library that allows us to easily use google maps API

### APIs
* Calendar API
* Google Map
* Google Places API
* TicketMaster API/Eventbrite
* Uber/Lyft  API
* Refuge API
* Possibly more
