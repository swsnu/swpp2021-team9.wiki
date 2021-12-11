### Table of Contents

- [1. Sprint 5 Plan](#1-sprint-5-plan)
- [2. Sprint 5 Achievements](#2-sprint-5-achievements)
- [3. Sprint 5 Challenge](#3-sprint-5-challenge)
- [4. Future Plans](#4-future-plans)

<br/>

## 1. Sprint 5 Plan
## Frontend & Connecting
### Header
 - [x] Sign out function
### Main Page
 - [x] Connecting to backend
 - [x] Design details
### Search Result Page
 - [x] Connecting to backend
 - [x] Design details
### Song Page
 - [x] Connecting to backend
### Create Cover Page
 - [x] Record Audio Syncing
 - [x] File Upload Syncing
### Profile Page
 - [x] Connecting to backend
 - [x] Profile image crop
 - [x] Design details

## Backend 
### User
 - [x] `/user/info/<id:int>/`
### Combination
 - [x] `/combination/main/` (moved from /song/main/)
### Song
 - [x] `/song/`
 - [x] `/song/main/` (moved to /combination/main/)
 - [x] `/song/search/?q=<key:str>/`
 - [x] `/song/info/<id:int>/`

## Other
- [x] Change DB
- [x] Deploy to EC2 server
- [ ] ML Recommendation
- [x] Connect Backend and Frontend
- [x] Alpha test
- [x] Fill dummy data for Demo


## 2. Sprint 5 Achievements
### 2.1 Frontend

Header, MainPage, SearchResultPage, SongPage, CreateCoverPage & ProfilePage were connected to backend.

Design details were implemented, such as the CD images in MainPage rotating when the corresponding band is playing.

A new & better library was implemented in CreateCoverPage that provides cut & merging service.

Regarding profile page, users can now upload and edit their profile image using image crop tool. Also, they can edit or register their bio, username and instruments they can play. Also you can see the users that you follow on your profile page. (For now, we have restricted the number of users to 3 users.)

**Overall coverage metric**

![image](https://user-images.githubusercontent.com/77932817/145669026-bd2b734a-346b-4685-b290-0bcb6be87a30.png)


**Lowest coverage**

![image](https://user-images.githubusercontent.com/69342392/145598949-3282246c-9820-4f52-8425-25f4d1128a28.png)

The file with the lowest coverage is `AudioEditor.ts`. It is responsible for converting and manipulating audio files using the Web Audio API. However, in the case of `Web Audio Api`, jsdom and jest did not support `AudioContext`, and unit tests are also conducted using a real web browser environment called `Karma` instead of `jest`. Therefore, we decided that it was difficult to conduct unit testing within project deadline, so we conducted only a certain part of the testing.



### 2.2 Backend
User views & Song views were implemented in sprint 5.

The `/song/main/` url which was originally used to recommended songs in MainPage was changed to `/combination/main/` which gives recommends as list of combinations. This is due to the fact that MainPage needs to be able to easily play the best bands(combinations) to the user. This change in API was applied in the Design & Planning page.

* Testing

**Overall coverage metric**

![image](https://user-images.githubusercontent.com/77932817/145669047-bc2f47b3-157b-453c-88bd-750023d9ae16.png)

**Lowest coverage**

![image](https://user-images.githubusercontent.com/77932817/145669057-77781d2e-59e4-4154-bed5-e23499388083.png)

Same as in Sprint 4; Since these files were made from initial settings, we chose to ignore them for the current sprint.

#### Design and Planning
* HTTP Data Format
was changed to apply the changes made in API, including the `/song/main/` url's change into `/combination/main/`.

## 3. Sprint 5 Challenge

To post cropped profile image, the format should be in Blob format. First time using react-image-crop, canvas.toBlob had to be implemented to suit the required format.

## 4. Future Plans
### 4.1 Frontend

Like and View-counting functions could not be implemented until Sprint 5. These will be implemented until the poster session and added to the report.
Profile Page design would be improved to be more user-friendly.
In the long term, the look & feel of each 'MetaBand' may be changed. Having each player's 'character' profiles appear together as if they're an actual band may suit the name more.

### 4.2 Backend

ML recommendation for main page could not be implemented until Sprint 5. This will be implemented until the poster session and added to the report.

In the long term, Search-related libraries or Machine Learning could be implemented into the search function.
