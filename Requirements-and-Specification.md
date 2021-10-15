### Table of Contents

- [1. Project Abstract](#1-project-abstract)
- [2. Customer](#2-customer)
- [3. Competitive Landscape](#3-competitive-landscape)
- [4. User Stories](#4-user-stories)
- [5. User Interface Requirements](#5-user-interface-requirements)
- [Document Revision History](#document-revision-history)

## 1. Project Abstract

> Bandcruit is a platform where band enthusiasts can easily create ***band cover contents*** regardless of time and space. A ***cover*** is defined as a rearrangement of an existing song for vocals and/or any instruments. In Bandcruit, you can ***record & upload*** song covers with your vocals or instruments, and ***listen*** to other people's covers.<br/> Bandcruit specializes in connectivity between covers. Among the covers of a particular song,<br/> **1)** Anyone can listen to combinations of any covers simultaneously, and<br/> **2)** Anyone can record their own cover while listening to that combination and upload it.<br/> For example, a `guitarist G` may add guitar lines while listening to `vocalist V`'s vocals and `drummer D`'s drums. Another `vocalist V2` may hear `G`'s guitars and record their own vocals to it. These kinds of interactions make it possible to have limitless amount of ***cover combinations***, and infinite possibilities for musical collaboration. Bandcruit aims to be a place for people of any musical background, where band enthusiasts can easily participate in musical activities and experience connections with other people without any constraints of real-time or off-line meetings.

## 2. Customer

### General

- People who are interested in creating music covers
- People who want to find others to play music with
- Beginners / Hobbyist musicians who want more experience of creating music
- Professional vocalist / instrumentalists who want to share their skill and collaborate with others

### Specific

## 3. Competitive Landscape

### Competitors

**[Kompoz](https://www.kompoz.com)**

- Website focused on collaborating on people's compositions
- Available for vocals & all instruments
- Team-based collaboration on projects: One person starts a project and requests collaboration

![image](https://user-images.githubusercontent.com/77932817/136314822-9d2f96e5-cde2-4567-9921-a3e7e90552ca.png)

**[Everysing](https://www.everysing.com/town.sm)**

- App/Website focused on vocal covers
- Vocals only
- People can upload 'Duets' to celebrities or others singing
- Limited connectivity: A 'Duet' itself cannot be used again for other people to sing with

![image](https://user-images.githubusercontent.com/77932817/136315696-2b4c864f-f8ee-4f9e-be34-ed6a0c7d15a7.png)

**[YAMAHA Syncroom](https://syncroom.yamaha.com/)**

- Standalone program for real-time online music sessions
- Available for vocals & all instruments
- Directed towards more skilled players
- Syncing problems exist between players with long distance

### Differentiation

- **Song-based collaboration**
  - People can freely add to any other cover for the same song
  - More opportunities for collaboration compared to team-based system
  - More beginner friendly since people in team-based system tend to look for more experienced players
- **Full connectivity**
  - Any cover can be used as a basis for another cover
  - More opportunities for collaboration
- **Available for vocals & all instruments**
  - Broader customer spectrum
- **No real-time playing**
  - Safe from restrictions of real-time playing such as sync problems
  - More beginner friendly since real-time playing is harder than pre-recording

## 4. User Stories
### **User Registeration**
**Sign Up (sprint 2)**
- Actors :  Guest 
- Preconditions : 
  - Guest never signed up before
  - Guest clicks login button in the main page
- Scenario : 
  - Guest clicks sign up in sign up/sign in page
  - Guest enters email, password
  - Sign Up Button is activated
  - Guest clicks Sign up Button
- Exception : 
  - Already signed up before -> should redirect to Sign in page
  - Does not enter email or password-> Sign Up Button disabled
- Acceptance Test : 
 - Email, Password saved properly for new User

**Sign In (sprint 2)**
- Actors  :  User
- Preconditions
  - User already signed up before
  - User clicks login button in the main page
- Scenario
  - User clicks sign in in sign up/sign up page
  - User enters email, password
  - Sign In Button is activated
  - User clicks Sign In Button
- Exception : 
  - Email, Password not saved in DB -> redirect to Sign Up Page
  - Does not enter email or password-> Sign Up Button disabled
- Acceptance Test : 
  - User status should change to logged-in 


### **Player bar**
**Player bar to Play music (sprint 2)**
- Actors  :  User
- Preconditions :
  - User selects a music
- Scenario :
  - When music is selected, the player bar appears at the bottom of the page.
  - Player bar shows title, cover icons, play control buttons(paly, pause, next, previous), and likes | dislikes button.
  - the next Button will move to the next music by recommendation order.
- Exception :
  - pass
- acceptance test :
  - Play selected music well.
  - Check the music control button works.
  - Check like | dislikes button works.

### **Main**
**Search Song (sprint 2)**
- Actors : All User or Guest
  - Preconditions: 
  - Input search keyword in search bar
- Scenario :
  - When clicking the search button, listing all songs match with keywords by matching order.
  - The end of the list, there is an “add Song” button that moves to RecordSongPage.
- Exception :
  - If the user is a Guest, when clicking the “add Song” button, move to the login page.
- acceptance test :
  - It shows all Songs that match with keywords.
  - The song is ordered by matching order.

**Listen Song (sprint 2)**
- Actors  : All Users or Guest
  - Preconditions :
  - In MainPage, there are list of songs
- Scenario :
  - When the user clicks music, music is started and shown in the “player bar”.
  - When the user clicks title of music, the page move to SongPage
- Exception :
  - pass
- acceptance test :
  - Music play well, and Music is on “player bar”
  - Move to SongPage correctly.

**Recommend music list (sprint 4)**
- Show Music list by recommendation order
- When not logged in, list music by population order

**Create New Song Page (sprint 3)**
- Actors : User
- Preconditions :
  - User is logged in
  - User searched for a particular song in the main page
  - Message that no one previously created that song page shows up
- Scenario :
  - Click ‘Create-New-Song-Page’ button
  - Enter Title, Singer, Genre, Youtube Reference Link, and description about that song
  - Click ‘Confirm’ Button
  - Move to ‘Cover’ Page
- Exception :
  - ‘Create-New-Song-Page’ button does not redirect to ‘Create Song’ page
  - One or more of title, singer, genre, link, description fields are empty
  - ‘Confirm’ button does not add new song page to existing song page lists
- Acceptance Test : 
  - New ‘Song Page’ instance created
  - Move to ‘Cover’ Page

### **Song**
**Listen to Combination (sprint 3)**
- Actors : User, Guest
- Preconditions : 
  - User searched for a particular song in the main page
  - Some other user already created that song page 
- Scenario : 
  - Click ‘Get Combination’ Button to select a combination or make custom combination
  - Click ‘Listen’ Button 
  - ‘Global Player bar’ pops up
- Exception :
  - ‘Listen’ Button clicked without clicking ‘Get Combination’ Button
- Acceptance Test : 
  - When combination selected, it plays properly 

**Make Custom Combination (sprint 3)**
- Actors : User, Guest
- Preconditions :
  - User searched for a particular song in the main page
  - Some other user already created that song page
- Scenario : 
  - Click ‘+’ Button 
  - Select an instrument type or an vocal 
  - Click ‘Get’ Button to choose a specific cover 
  - Repeat 1-3 until you have completed making a custom combination
- Exception : 
  - No instrument/vocal type is selected
  - For each selected type, no cover is selected
- Acceptance Test :
  - All selected cover is included in the custom-made combination
  - If the selected combination does not exist, it should be newly added to the combination list

**Select covers for each instrument or vocal (sprint 3,4)**
- Actor : User, Guest
- Preconditions : 
  - User searched for a particular song in the main page
  - Some other user already created that song page
  - User clicked ‘+’ button 
  - User selected specific instrument type or vocal
- Scenario
  - (Optional) Click Name to jump to User Profile
  - (Optional) Click Title to jump to cover detail page
  - (Optional) Click each tag to jump to search Result page
  - Click ‘Get’ Button to choose a cover 
  - ‘Selected Cover Title’ is shown next to the chosen instrument type/ vocal
  - (Optional) Click ‘Cover Row’ and Listen to one instrument or one cover
- Exception
  - Clicking Name, Title, Tag does not redirect to corresponding page
  - After clicking ‘Get’ Button, ‘Selected Cover Title’ is not shown next to chosen instrument type/vocal
  - Clicking ‘Cover Row’ does not play the selected cover
- Acceptance Test
  - Every ‘jump’ works well
  - Corresponding ‘Selected Cover Title’ is shown properly
  - Listening to the selected cover works properly

### **Cover**
**Record new cover on cover combinations with RecordCoverPage (sprint 3)**
- Actors : Player User
- Preconditions :
  - user should logged in
  - user selected covers, and clicked “record’ button
- Scenario :
  - User plays his own play while listening to the selected cover combination or reference youtube song. Then, click the ‘Next’ button.
  - The user fills the title, selects the instrument and genre, and adds tags.
  - User can save this cover with ‘save’ button
  - Move to CoverPage
- Exception :
  - The user does not record
  - The user does not fill the title nor select the instrument.
- acceptance test :
  - The user records his or her own play, selects an instrument and fills the title of this cover. Then save a new cover in the selected song.


**Listen to the Cover in Cover Page (sprint 3)**
- Actors : Player Users, anonymous Users
- Preconditions :
  - A user clicks the title of a cover in a SongPage.
- Scenario :
  - On the right side of the Cover Page, the user can find a headset button. 
  - When the user clicks this button, the user can see a music player.
  - This music player can play cover of this Cover page
- Exception :
  - None
- acceptance test :
  - When the user clicks play button, just play the cover

**Show Cover Information (sprint 3)**
- actors : Player Users, anonymous Users
- Preconditions :
  - A user clicks the title of a cover in a SongPage.
- Scenario :
  - The user can see the genre, description, cover combination that is used for recording, and tags of this Cover.
- Exception :
  - None
- acceptance test :
  - User can see right Cover information clearly

**Edit Cover Information (sprint 4)**
- actors : author of this Cover Page,  Admin User
- Preconditions :
  - the author or admin user is in CoverPage and clicks the ‘info’ button.
- Scenario :
  - When the user clicks the 'edit’ button, the page is replaced with EditCoverPage which looks like RecordCoverPage’s second page.
  - After edits, the user can save information with the ‘save’ button.
- Exception :
  - When the user clicks ‘save’ button, with black elements
- acceptance test :
  - After the user changes information and clicks the ‘save’ button, check whether the information is changed corectly.

**Remove cover songs (sprint 3)**
- actors : author of this Cover Page, Admin User
- Precondition :
  - A user is in his or her CoverPage.
- Scenario :
  - User clicks the ‘delete’ button to delete the cover of this CoverPage
- Exception :
  - Remove cover that already used by another user
- acceptance test :
  - Remove the cover page with its comment, its tag, its likes and so on.


### **Profile(sprint 3,4)**
- Listing Covers
  - listing all covers that user made
- Follow
  - show following and follower counts
  - following this profile
- bio
  - Show bio that user wrote

## 5. User Interface Requirements

### 1) Main Page
<img width="808" alt="메인페이지" src="https://user-images.githubusercontent.com/69342392/137471232-02422395-1253-46b4-9be5-5bed30e789d3.png">

### 2) Song Page
<img width="601" alt="Song Page" src="https://user-images.githubusercontent.com/69342392/137471571-8c5d13ae-fb8e-4df9-ae1b-8b419fef4e9f.png">

### 3) Cover Page
<img width="267" alt="Cover Page" src="https://user-images.githubusercontent.com/69342392/137471652-0f4a6398-4cdc-4331-ae46-a76e7d852f4d.png">

### 4) Create Cover Page (record new cover)
<img width="595" alt="Create Cover" src="https://user-images.githubusercontent.com/69342392/137471751-ddb20604-9010-4179-8f50-7520ecaaf82c.png">

### 5) Create Song Page
<img width="652" alt="Create Song Page" src="https://user-images.githubusercontent.com/69342392/137471831-1ed31ec9-86c2-482a-aa4f-ec9528ea16a8.png">

### 6) User Profile
<img width="383" alt="User Profile" src="https://user-images.githubusercontent.com/69342392/137472007-bd4c07e7-3d33-4326-93bc-8945ea8ae2ec.png">

## Document Revision History
- `Rev. 1.0 YYYY-MM-DD` - initial version
