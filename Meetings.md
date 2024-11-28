# Meeting 1 October 4, 2024:
Members in Attendance: Daniel, Inna, Nelson, Ellen, Ray

**Meeting Notes:**

* Discussed the requirements for the storyboard
* Looked over the CRC Cards
* Worked on Project Part 2:
  * Daniel worked on CRC Cards
  * Inna, Nelson, Ray and Ellen worked on Storyboard



# Meeting 2 October 8, 2024:
October 8 - Weekly Meeting W/ Sam
Members in Attendance: Everyone

**Meeting Notes:**

To do list that Sam suggested:
  1. Update user stories to add the acceptance criteria in GitHub.
  2. Add assignee/assignees for each user story.
  3. Update Figma to show transitions from one page to another.
  4. Update Figma to display the data transferred from one page to another.
  5. Update Wiki in GitHub to show different parts of Project Part 2 and their respective links.

# Meeting 3 October 10, 2024
Members in Attendance: Nelson, Ray, Inna, Daniel, Vansh

**Meeting Notes:**
* Assigned tasks based on user stories
* Users:
  * Ellen
  * Inna
  * Nelson
* Organizers:
  * Daniel
  * Vansh
* Admin:
  * Ray
* Updated acceptance criteria on all user stories: everyone
* Storyboard flow finished: Vansh

# Meeting 4 October 15, 2024
Members in Attendance: Everyone

**Meeting Notes:**
* Talked to Sam about Project Part 3
  * Watch out for combining UI Test and Unit Tests
  * Use the feedback Sam gives us and fix the issues for our Part 3
  * Update any changes in UI mockup
  * Documenting meetings (add to github)
  * Have a demo app to show basic functionality
  * Firestore database set up before the half way point
  * Send data to firestore
  * For every class have documentation, description of what it does
* Decided that next meeting will be Wednesday Oct 15th

# Meeting 5 October 16, 2024
Members in Attendance: Ellen, Inna, Nelson, Ray, Daniel

**Meeting Notes:**
* Create initial Android Studio Project - Nelson and Ray
* Added firebase to the project - Nelson
* Created weekly sprint planning - Inna and Ellen
  * assigned userstories to individuals and made a plan on what to finish this week


# Meeting 6 October 22, 2024
Meeting with Sam
Attendees: Ray, Nelson, Inna, Ellen, Daniel, Vansh (came later)

Went through sprint meeting with Sam What everyone did/is working on

View with total entrants and events, etc, and see the whole picture in a single view

Create a unique ID with (concatenating) name and device ID to generate unique profile pictures for each user

Feedback from Sam:

* Structure the CRC cards so they are under each header  
* Entrant, Admin, Organizer and the separate actions that they perform  
* Need a screen after creating an event -> it has to have QR code that is made after creating an event  
* Attendees/declined/waiting lists -> have a button to send notifications  
* If things are automatic, we have to put it in our backlog  
* Adding a button instead of having notifications sent out automatically  
* Label data between screens  
* Use realistic data for screens  


# Meeting 7 October 23, 2024
Members in Attendance: Ellen, Inna, Nelson, Ray, Daniel, Vansh

Sprint Planning 2 ...


How we worked on the Feedback from Sam:

* Structure the CRC cards so they are under each header  
- Daniel is working on it
* Seperate Entrant, Admin, Organizer and the separate actions that they perform for CRC Cards
- Daniel is workin on it
* Need a screen after creating an event -> it has to have QR code that is made after creating an event  
- Vansh did this on android studio, Ellen added it to figma
* Attendees/declined/waiting lists -> have a button to send notifications                               
-When the "Choose" button is clicked as an organizer, it sends a notification to the users.
* If things are automatic, we have to put it in our backlog                                                    
-Since Notifcations are sent by click of a button, there is no automacy
* Adding a button instead of having notifications sent out automatically                                          
-Already Done Prior to receiving feedback 
* Label data between screens  
- Ray did this
* Use realistic data for screens
- Ellen did this

Refer to this [Sprint 2 Meeting Notes](https://github.com/CMPUT301F24cooked1/wagyu/wiki/Sprint-2-Planning)
  
# Meeting 8 October 29, 2024
Weekly Meeting with Sam: everyone!!

Feedback:
- notifications:
  - Sam thinks we should put a notify button for every list where organizers can send notifs to those people in the list
  - People who already got the notification sent should not be sent another notification
  - When people decline, they should be sampled from the list of people who didn't get picked
  - have 2 screens, a rejected screen where users didn't get chosen and a declined list where people declined the invite
- profile pictures:
  - any photo that's replaced will not show up in the firebase / admin delete image screen
- Use realistic data on figma

- Testing:
  - Unit test : 
  - entrants -> checks for how many parameters, confirms how many constructors is expected
  - don't have name and email, make sure they don't join the waiting list
  - input tests, make sure each input accepts the correct inputs
  - at least 10 unit tests and 10 unit tests for UI tests
  - are the buttons clicked, do they go to the right screens, etc.
  - Think about what the app needs and what will break the app, test them
- Start UML diagram - make sure it captures all the classes that have attributes
- Have documentation for every class - what each class does and methods
- There's a unique thing we can implement that will allow us to get extra parts 

- Edge Cases: (places we could potentially lose marks)
  - not having enough unit tests / UI tests
  - didn't address the feedback he gave us
  - MVC folders, - put all the models in the same folder, all activities in the same folder, etc. -> not required but suggested


# Meeting 9 Nov 5, 2024
Attendance: Everyone!!

Feedback:
- profile picture should be unique (can be done later)
- MVC - separate the classes to different folders
- Unit Tests - 1 per user story
- UI - have to do for all classes
- Extra Features:
  - dark/light mode
  - dashboard with data
- if app crashes, we lost marks

# Meeting 10 Nov 19, 2024
Attendance: Everyone!!  

We demoed our app to Sam and he gave us feedback.  

Feedback:
- Transitions have to be better - tell the audience what the next person is presenting
- Modify the story of our presentation, make sure that we are saying we are solving the problem of not having enough capacity of accommodating everyone but we are giving them a fair chance at choosing
- Fix the constraints
- Remove text on QR code
- Make the button to scan better?
- Keep the skip QR code button and fix it so it looks better
- Lots of empty spaces we should add stuff to it
- Keep the fonts the same
- UI needs retouching
- No device ID for admin in profile


# Meeting 11 Nov 26, 2024
Attendance: Everyone!!  

We demoed our app to Sam and he gave us feedback.  

Feedback:
- Work on the Demo, make it engaging
- Fix up the UI, add BottomNavigationBar to all the screens
- Chnage up camera icon while trying to join an event
- Add full coverage testing
