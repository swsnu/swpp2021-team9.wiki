### Table of Contents

- [1. Sprint 2 Plan](#1-sprint-2-plan)
- [2. Sprint 2 Achievements](#2-sprint-2-achievements)
- [3. Sprint 2 Challenge](#3-sprint-2-challenge)
- [4. Next Sprint Plan](#4-next-sprint-plan)
- [Document Revision History](#document-revision-history)

<br/>

## 1. Sprint 2 Plan
### 1.1 User Registration
  - Sign Up / Sign In 
### 1.2 Player bar
 - Player bar plays song
### 1.3 Main Page
 - Search Music
 - Listen to Music
### 1.4 Design and Planning Document 

## 2. Sprint 2 Achievements
### 2.1 Completed Design and Planning Document
* System Architecture (Model, View, Controller)
* Design Details (Frontend Design, Algorithms, Backend Design)
* Implementation Plan (Backend, Frontend)
* Testing Plan
### 2.2 Github
* Frontend, Backend Initialization
* Travis CI Setting 
* Updated Issue Templates 

## 3. Sprint 2 Challenge
We have considered two alternatives to implmement view count. One way was to declare view count as integer in cover model and to increment this variable by 1 when there is curl -X GET/api/cover/<id>/ request. Another way was to count view based on log. We have chosen the second alternative because real time view count is not cruical in our service. 

### 3.1 Design and Planning : 
## 4. Next Sprint Plan
### 4.1 Backend Implmentation Plan

|#|Model|API|Difficulty|Time|Sprint|Assignee|
|:-:|:-|:-|:-:|:-:|:-:|:-:|
|`B0.1`|**Initializing**|make model|★★☆☆☆|2|4|종선|
|`B1.1`|**User**|`/user/signup/`|★★☆☆☆|2|4|형욱|
|`B1.2`||`/user/signin/`|★☆☆☆☆|1|4|형욱|
|`B1.3`||`/user/signout/`|★☆☆☆☆|1|4|형욱|
|`B1.4`||`/user/info/<id:int>/`|★☆☆☆☆|1|4|형욱|
|`B2.1`|**Instrument**|`/instrument/`|★☆☆☆☆|1|4|태원|
|`B3.1`|**Cover**|`/cover/<songid:int>/`|★★☆☆☆|1|4|태원|
|`B3.2`||`/cover/<songid:int>/<instrumentid:int>/`|★★☆☆☆|2|4|태원|
|`B3.3`||`/cover/info/<id:int>/`|★★★☆☆|2|4|태원|
|`B4.1`|**Combination**|`/combination/<songid:int>/`|★★☆☆☆|2|4|정윤|
|`B4.2`||`/combination/info/<id:int>/`|★☆☆☆☆|1|4|정윤|
|`B5.1`|**Song**|`/song/`|★★☆☆☆|2|4|정윤|
|`B5.2`||`/song/main/` ***Needs song recommendation**|★★★★☆|4|4|정윤|
|`B5.3`||`/song/search/?q=<key:str>/`|★★☆☆☆|2|4|정윤|
|`B5.4`||`/song/info/<id:int>/`|★★☆☆☆|2|4|정윤|

### 4.2 Frontend Implementation Plan

|#|Page/Component|Feature|Dependency|Difficulty|Time|Sprint|Assignee|
|:-:|:-|:-|:-|:-:|:-:|:-:|:-:|
|`F1.1`|**Header**|Design, sign in / sign up buttons||★☆☆☆☆|1|3|종선|
|`F1.3`||Sign out function|`B1.3`|★☆☆☆☆|2|4|종선|
|`F1.3`||Search bar, simple search algorithm||★★★☆☆|2|3|종선|
|`F2.1`|**Player Bar**|Dummy player bar||★☆☆☆☆|1|3|종선|
|`F2.2`||Song playing, Play/Pause funciton|`F2.1`|★★★☆☆|2|3|종선|
|`F2.3`||Previous/Next function|`F2.2, B4.1`|★★★☆☆|2|3|종선|
|`F3.1`|**Album** (item of album list)|Dummy design||★☆☆☆☆|1|3|정윤|
|`F3.2`||Play function|`F2.1, F3.1`|★☆☆☆☆|1|3|정윤|
|`F3.3`||Spinning CD design|`F3.1`|★★☆☆☆|1|3|정윤|
|`F4.1`|**Mini Player**|Dummy design||★☆☆☆☆|1|3|종선|
|`F4.2`||Song playing, Play/Pause funciton|`F4.1`|★★★☆☆|2|3|종선|
|`F5.1`|**Main Page**|Album list without recommendation algorithm|`F3.1, B5.1`|★★☆☆☆|2|3|정윤|
|`F6.1`|**Sign Up, Sign In Page**|Input, dummy button||★☆☆☆☆|1|4|정윤|
|`F6.2`||Connecting backend, authorization|`F6.1, B1.1, B1.2`|★★★☆☆|2|4|정윤|
|`F7.1`|**Search Result Page**|Album list without query matching|`F3.1, B5.1`|★★☆☆☆|1|3|정윤|
|`F7.2`||Add song button||★☆☆☆☆|1|3|정윤|
|`F8.1`|**Song Page**|Song info area|`B5.4`|★★☆☆☆|1|3|태원|
|`F8.2`||Top combination list|`F2.1, B5.1, B4.1, B4.2`|★★★☆☆|2|3,4|태원|
|`F8.3`||Top cover list|`F4.1, B4.1, B3.1, B3.3`|★★★☆☆|2|3,4|태원|
|`F8.4`||Combination making function|`F8.2, F8.3`|★★★☆☆|2|3,4|태원|
|`F9.1`|**Create Song Page**|Input, confirm button|`B5.1`|★★☆☆☆|1|3|태원|
|`F10.1`|**Cover Page**|Cover info area|`B3.1, B3.3`|★★☆☆☆|1|3|종선|
|`F10.2`||Listen area|`F4.1`|★★☆☆☆|1|3|종선|
|`F10.3`||Delete cover|`F10.1`|★☆☆☆☆|1|3|종선|
|`F11.1`|**Create Cover Page**|Reference youtube video player||★★★☆☆|1|3|형욱|
|`F11.2`||Combination audio player|`F4.1, B4.1, B3.3`|★☆☆☆☆|1|3|형욱|
|`F11.3`||Reference area|`F11.1, F11.2`|★★☆☆☆|1|3|형욱|
|`F11.4`||Record function||★★★★☆|3|3|형욱|
|`F11.8`||Step 2: Preview page|`F11.2`|★★☆☆☆|1|3|형욱|
|`F11.9`||Step 3: Info page|`B3.3`|★☆☆☆☆|1|3|형욱|
|`F11.10`||Prev / next buttons||★☆☆☆☆|1|3|형욱|
|`F12.1`|**User Profile Page**|Basic info area, bio area|`B1.4`|★★☆☆☆|1|4|정윤|
|`F12.2`||Cover area|`F4.1, B3.3`|★★☆☆☆|1|4|정윤|



