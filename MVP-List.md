# MVP List

PhanCamp, a bandcamp clone, is a music service that lets artists upload their music, and allows fans to discover new music, stream music, and download music if they choose.
### Starting Date (01.19.2021)

### 1. Hosting on Heroku (01.19.2021)

### 2. New account creation, login, guest/demo login (01.19.2021, 2 days)
- users can sign up for the site, and login and log out
- invalid credentials on signup/signin will result in errors being rendered
- a demo login to bypass signup procedure
- users cannot upload music without first signing in

### 3. Artist Page (01.21.2021, 2 days)
- features one album on landing, with:
  - track listing
  - genre
  - description
  - release date
- displays artist's other available albums as tiles on a sidebar
- has space for song player
- has a tab link on banner labeled `music` that renders all artists albums as thumbnails

### 4. Song Player (01.23.2021, 2 days)
- does not auto play
- defaults to first track on featured album
- has a play button that when clicked displays:
  - track being played
  - track duration
- on click, track list will play selected song

### 5. Search (01.25.2021, 2 days)
- searches artist names, album names, and track names
- displays most relevant result in a drop down as you type
- when submitted, renders a list of results with corresponding thumbnail
- list, when clicked, renders appropriate content

### 6. Upload/Download (01.27.2021, 2 days)
- track listings have links to download a single track
- album has a link to download entire album (below album art)
- users can submit content to upload to the website

### 7. Production README.md (01.29.2021, 0.15 days)

### BONUS - Purchase Songs
- users can purchase tracks, adding them permanently to their account
- user has a purchases songs section of account

### BONUS - Follows
- users can follow their favorite Artist(s)
- the follow button will display the status of the follow (follow, unfollow)
- artist page will have a follow button