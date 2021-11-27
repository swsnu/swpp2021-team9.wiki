### Table of Contents

- [1. Sprint 4 Plan](#1-sprint-4-plan)
- [2. Sprint 4 Achievements](#2-sprint-4-achievements)
- [3. Sprint 4 Challenge](#3-sprint-4-challenge)
- [4. Next Sprint Plan](#4-next-sprint-plan)

<br/>

## 1. Sprint 4 Plan
## Frontend
### Header
 - [ ] Sign out function
### Signin/Signup Page
 - [ ] SignIn Page
 - [ ] SignUp Page
### Create Cover Page
 - [ ] Combination audio player
 - [ ] Record Audio Syncing
 - [ ] File Upload Function
 - [ ] File Upload Syncing
### Cover Page
 - [ ] Cover info area
 - [ ] Listen area
 - [ ] Delete cover
 - [ ] Edit Cover Info
### User Profile Page
 - [ ] Basic info area, bio area
 - [ ] Cover area
 - [ ] Name, bio editing
 - [ ] Profile photo editing
### Mini Player
 - [ ] Dummy design 
 - [ ] Song playing, Play/Pause function 

## Backend 
### Initializing
 - [ ] Make model
### User
 - [ ] `/user/signup/`
 - [ ] `/user/signin/`
 - [ ] `/user/signout/`
 - [ ] `/user/info/<id:int>/`
### Instrument
 - [ ] `/instrument/`
### Cover
 - [ ] `/cover/<songid:int>/`
 - [ ] `
 - [ ] `

## 2. Sprint 4 Achievements
### 2.1 Frontend
* Cover Page
...

were implemented in sprint 4.

### 2.2 Backend
* Cover views
* Instrument views



## 3. Sprint 4 Challenge

#### TrackPlayer

We need a device that can play various covers at the same time, but HTMLMediaElement can only play one audio at a time.   
One possible solution is to combine covers in backend server and then provide to user, but it is not optimal since 1) saving all possible combinations to the server is space-consuming and 1) user may experience long delay due to combining covers in real-time.   
So, we designed a new TrackPlayer that can play many covers at the same time with multiple HTMLAudioElements.   
Test results show that even when 100 covers were played at once, the time difference between each covers were less than 1ms, providing a good quality playback environment.
We designed a state machine with states of `init`, `loading`, `wait`, `play`, `pause`, and `ended` so that basic player functions can work without problems.


## 4. Next Sprint Plan
### 4.1 Backend Implmentation Plan

|#|Model|API|Difficulty|Time|Sprint|Assignee|
|:-:|:-|:-|:-:|:-:|:-:|:-:|
|`B0.1`|**Initializing**|make model|★★☆☆☆|2|4|종선|
|`B1.1`|**User**|`/user/signup/`|★★☆☆☆|2|4|정윤|
|`B1.2`||`/user/signin/`|★☆☆☆☆|1|4|정윤|
|`B1.3`||`/user/signout/`|★☆☆☆☆|1|4|정윤|
|`B1.4`||`/user/info/<id:int>/`|★☆☆☆☆|1|4|정윤|
|`B4.1`|**Combination**|`/combination/<songid:int>/`|★★☆☆☆|2|4|태원|
|`B4.2`||`/combination/info/<id:int>/`|★☆☆☆☆|1|4|태원|
|`B5.1`|**Song**|`/song/`|★★☆☆☆|2|4|형욱|
|`B5.2`||`/song/main/` ***Needs song recommendation**|★★★★☆|4|4|형욱, 종선|
|`B5.3`||`/song/search/?q=<key:str>/`|★★☆☆☆|2|4|형욱|
|`B5.4`||`/song/info/<id:int>/`|★★☆☆☆|2|4|형욱|

### 4.2 Frontend Implementation Plan

|#|Page/Component|Feature|Dependency|Difficulty|Time|Sprint|Assignee|
|:-:|:-|:-|:-|:-:|:-:|:-:|:-:|
|`F1.3`||Sign out function|`B1.3`|★☆☆☆☆|2|4|종선|
|`F4.1`|**Mini Player**|Dummy design||★☆☆☆☆|1|4|종선|
|`F4.2`||Song playing, Play/Pause function|`F4.1`|★★★☆☆|2|4|종선|
|`F6.1`|**Sign Up, Sign In Page**|Input, dummy button||★☆☆☆☆|1|4|정윤|
|`F6.2`||Connecting backend, authorization|`F6.1, B1.1, B1.2`|★★★☆☆|2|4|정윤|
|`F10.1`|**Cover Page**|Cover info area|`B3.1, B3.3`|★★☆☆☆|1|4|종선|
|`F10.2`||Listen area|`F4.1`|★★☆☆☆|1|4|종선|
|`F10.3`||Delete cover|`F10.1`|★☆☆☆☆|1|4|종선|
|`F11.5`|**Create Cover Page**|Record syncing|`F11.4`|★★★★★|4|4|형욱, 태원|
|`F11.6`||File upload function||★★★☆☆|2|4|형욱|
|`F11.7`||File upload syncing|`F11.6`|★★★★★|3|4|형욱, 태원|
|`F12.1`|**User Profile Page**|Basic info area, bio area|`B1.4`|★★☆☆☆|1|4|정윤|
|`F12.2`||Cover area|`F4.1, B3.3`|★★☆☆☆|1|4|정윤|
|`F12.3`||name, bio editing|`F12.1`|★★☆☆☆|1|4|정윤|
|`F12.4`||Profile photo editing|`F12.1`|★★★☆☆|1|4|정윤|

### 4.3 Other
* Change DB
* Deploy to EC2 server
* ML Recommendation
* Connect Backend and Fronend
* Alpha test
* Fill dummy data for Demo

