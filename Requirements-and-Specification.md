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
**Sign Up**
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

**Sign In**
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

**Create New Song Page**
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

**Listen to Combination**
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

**Make Custom Combination**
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

**Select covers for each instrument or vocal**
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
