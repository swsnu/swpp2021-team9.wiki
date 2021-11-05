## MidPresentation Structure
1. Short Intro about Bandcruit project (2 min)
2. Live Demo (8 min)
3. QnA (3 min)

## Short Introduction
1. Service Description
   * Goal and objective of our service
2. Architecture
3. ML feature

## Live Demo
### 0. Wrapper
This element wraps all pages.
It show search, signin, signup buttons, and logo on top of each pages.
On botton of each pages, it show PlayerBar.

### 1. Main Page
The page that is shown to access other detailed function pages

#### Test:
* Album list (without recommendation algorithm) is shown
* Player bar with Singer-Song Title and Like/Unlike button is shown below 
* Click 'Search' button to redirect to 'Search Result' Page 
* Click each 'Album' to play a song

### 2. Search Result Page
The page that is shown when user searches song name on the main page 

#### Test:
* Album list (without matching the query) is shown
* Click 'Add song' button to redirect to 'Add Song' Page

### 3. Album
Frontend Design that corresponds to a song page

#### Test:
* Show when an album thumbnail is clicked, a song is played
* Show when an Singer-Song Title is clicked, redirects to song page
* Show spinning CD Design on the main page

### 4. Create Song Page
The page used to create new song pages

#### Test:
* Show the page design and submit button
* Actually creating song page is not possible due to backend being implemented in Sprint 4

### 5. Song Page
The page where top combinations are shown and new combinations can be made

#### Test:
* Show the top combination list
* Show the process of making a custom combination:
  * Press the '+' button
  * Select instrument from list
  * Select cover from top cover list
* Show when 'record' button is clicked, redirects to Create Cover Page

### 6. Create Cover Page
Page to register a new cover song.
It consists of four steps.
1. Listening to a song to refer to before recording.
2. Recording or uploading a song.
3. Play uploaded music.
4. Enter detailed information.

#### Test
* Click YouTube player and play the video.
* Click the play button of the mini player to play the song.
* Record the song and check if it's uploaded.
* Playing uploaded music.
* Check if it's normally entered in detail input.

### 7. Cover Page
The page where show information of each cover

#### Test:
* Show information of each cover.
* Paly cover with mini player.


### 8. PlayerBar
This is a music player that can play combination of multiple covers, using `<audio>`s of html.

#### Text
* Click play button and play combinations of covers.