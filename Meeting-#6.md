# Demo
## Feedback for Part 3

### Event details
* Some crashes that just need fixing, lots of the ui is set up with some behaviours 

### Events 
* the hash map implementation could be a struggle, just have the separate lists attached to the event 
* separate lists attached at the event level not within UserListManager
* instead of delay, use time comparison 
* queue in the event? reg open and take the timestamp of that, organizer 
* there needs to be a waitlist period and a registration period 
* auto-replacement
* scrap delay 

### MyEvents and Event Creation
* android has its own time checker, no need to check it on your own 
* add the asterisks to indicate mandatory fields
* QR code needs to be set up like now
* QRcode is stored as text, but its actual development and showcasing is within the app itself and you render as QR code there (hash, theres a method for this)
* for image, store the path find the path and showcase

### Profile Creation 
* when you delete a profile, it deletes the profile in the database but its information is still present on the screen 
* for delete profile, add a dialogue pop up to confirm if user really wants to 

### Notifications
* not really there since database wasn't running quite yet
* link users and notifications 
* you can have a collections within collections
  * user can have a collection of notifications 
  * separate notifications they have viewed from the ones they haven't OR-> flag in each notification (userViewed = false, some ui aspect to showcase this like a red dot set to visible or invisible depending on flag)
    * either of these would help with the fact once a user views a notification, they would disappear but admin would still need access to them 
  * this would help with notification history viewing also (is this needed?)
* remove deviceID since others can see it 
* for admin to look through notifications, they could find a user and look through their notifications 
* conditionally set button on content for notification view, you could change the name of the button so its more explicit 

### Other Advice 
* if you want to use tags, just give the event an array of tags and append to it with its creation (this means create events needs an add tag portion)
* group things better within the directory
* move more things from backlog, just being more active there in general 
* make more UI tests, also in the wrong folder so just move it  
* push to main way more, less conflicts, even if its comment code 
* start UML now (not said in meeting but just to mention)
* honestly just do it yourself for certain parts even if someone else is working on it, just compare and choose 
* images need to be set up now, so admin stuff can be done 
* maybe take a pause on geolocation and admin, focus on other stuff as the stuff before needs to be complete or at least close to
* break into teams to split work
* get database stuff done today or at least really soon
* getting QR and image set up for the db
* comment more,  

## For presentation 
* It's in-front of everyone...
* Make a script, so everyone has an idea of what they are gonna say 

# Sprint Planning 
## Monika 
* making database functions consisted with new event class 
* adding methods for notifications
## Riya
* planning how to access notifications
## Chanelle 
* making it so the user cant see the values they entered in profile creation
* working on viewing already created profile
## Hana 
* working more with qr codes -> eventID scanned to event details for that event 
* adding a different range, waitlist period AND registration period 
* more on entrant viewing, how to have download as csv 
* admin planning 
## Nour
* working with the new added range of dates and registration/joining waitlist 