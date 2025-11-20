# Demo
## Feedback for Part 3

### Event details
* Some crashes that just need fixing, lots of the ui is set up with some behaviours 

### Events 
* the hash map implementation could be a struggle, just have the separate lists attached to the event 
* separate lists attached at the event level not within UserListManager
* 

### MyEvents and Event Creation
* android has its own time checker, no need to check it on your own 
* add the asterisks to indicate mandatory fields
* QR code needs to be set up like now
* qrcode is stored as text, render as qr code (hash, theres a method for this)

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
* make more UI tests, also in the wrong folder so just move it  
* push to main way more, less conflicts, even if its comment code 
* start UML now (not said in meeting but just to mention)
* honestly just do it yourself for certain parts even if someone else is working on it, just compare and choose 
* images need to be set up now, so admin stuff can be done 
* maybe take a pause on geolocation and admin, focus on other stuff as the stuff before needs to be complete or at least close to
* break into teams to split work
* get database stuff done today or at least really soon
  * getting qr and image set up for the db
* comment more,  

## For presentation 
* It's in-front of everyone...
* Make a script, so everyone has an idea of what they are gonna say 