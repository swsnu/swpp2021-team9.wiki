### Table of Contents

- [1. Sprint 3 Plan](#1-sprint-3-plan)
- [2. Sprint 3 Achievements](#2-sprint-3-achievements)
- [3. Sprint 3 Challenge](#3-sprint-3-challenge)
- [4. Next Sprint Plan](#4-next-sprint-plan)

<br/>

## 1. Sprint 3 Plan
User interface was mainly implemented for mid-term presentation.
## Frontend 
### 1.1 Player bar and Header
 - [x] Dummy player bar (done)
 - [x] Design, sign in / sign up buttons (done)
 - [x] Search bar, simple search algorithm (done)
 - [x] Song playing, Play/Pause function (done)
 - [x] Previous/Next function (done)
### 1.2 Song Page
 - [x] Make Combination (done)
 - [x] Song info area (done)
 - [x] Top combination list	(done)
 - [x] Top cover list (done)
 - [x] Combination making function (done)
### 1.3 Main Page, Album Component
 - [x] Dummy design (done)
 - [x] Play function (done)
 - [x] Spinning CD design (done)
### 1.4 Create Song Page
 - [x] Input, confirm button (done)
### 1.5 Create Cover Page
 - [x] Reference youtube video player (done)
 - [ ] Combination audio player 
 - [x] Reference area (done)
 - [x] Record function (done)
 - [x] Step 2: Preview page (done)
 - [x] Step 3: Info page (done)
 - [x] Prev / next buttons (done)
### 1.6 Cover Page
 - [ ] Cover info area
 - [ ] Listen area
 - [ ] Delete cover
### 1.7 Mini Player
 - [ ] Dummy design 
 - [ ] Song playing, Play/Pause function 

## 2. Sprint 3 Achievements
### 2.1 Frontend user interface is almost implemented.
* Player bar
* Header
* Song page and Create Song page
* Create Cover page
* Main Page

were implemented in sprint 3.

### 2.2 Github
* coverall settings

### 2.3 Mid-term presentation and Live Demo

## 3. Sprint 3 Challenge
When implementing the part to record music and check recorded sounds using the web audio API, libraries using vanilla javascript have become widely used. I had a hard time figuring out how to use this in React and writing test codes. In particular, the fact that jest does not support the web audio API made me spend a lot of time googling.([GoGiant1](https://github.com/GoGiants1)) 

## 4. Next Sprint Plan
### 4.1 Backend Implmentation Plan

|#|Model|API|Difficulty|Time|Sprint|Assignee|
|:-:|:-|:-|:-:|:-:|:-:|:-:|
|`B0.1`|**Initializing**|make model|★★☆☆☆|2|4|종선|
|`B1.1`|**User**|`/user/signup/`|★★☆☆☆|2|4|정윤|
|`B1.2`||`/user/signin/`|★☆☆☆☆|1|4|정윤|
|`B1.3`||`/user/signout/`|★☆☆☆☆|1|4|정윤|
|`B1.4`||`/user/info/<id:int>/`|★☆☆☆☆|1|4|정윤|
|`B2.1`|**Instrument**|`/instrument/`|★☆☆☆☆|1|4|태원|
|`B3.1`|**Cover**|`/cover/<songid:int>/`|★★☆☆☆|1|4|태원|
|`B3.2`||`/cover/<songid:int>/<instrumentid:int>/`|★★☆☆☆|2|4|태원|
|`B3.3`||`/cover/info/<id:int>/`|★★★☆☆|2|4|종선|
|`B3.4`||`/cover/like/<id:int>/`|★☆☆☆☆|1|4|태원|
|`B4.1`|**Combination**|`/combination/<songid:int>/`|★★☆☆☆|2|4|태원|
|`B4.2`||`/combination/info/<id:int>/`|★☆☆☆☆|1|4|태원|
|`B4.3`||`/combination/like/<id:int>/`|★☆☆☆☆|1|4|태원|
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

---
- Tag: [#42](https://github.com/swsnu/swpp2021-team9/pull/42)
