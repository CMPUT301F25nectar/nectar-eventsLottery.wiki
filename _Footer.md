### User

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Keeps personal details such as name, email, device id and phone number | `DataManager` |
| Allows users to enable or disable event notifications | `NotificationHandler` |
| Maintains user preferences such as notification and accessibility settings| `UserActivity` |
| Updates profile details or deletes account when requested | `Event` |
| Retrieves saved preferences when the user logs in or the app launches | `WaitlistManager` |
| Keeps record of joined events and waitlist status | `EventManager` |
| Receives and stores notifications when selected or not selected in the lottery draw | `OrganizerActivity` |
| Provides device location when joining an event that requires geolocation | `ImageHandler` |
| Creates, edits, publishes, or deletes events when the user has organizer privileges | `AdminActivity` |
| Uploads and manages event posters when the user has organizer privileges |  |
| Manages entrant lists and performs lottery draws when the user has organizer privileges |  |
| Views, reviews, and removes events, users, or images when the user has admin privileges |  |
| Reviews notifications and system logs when the user has admin privileges |  |
| Oversees fairness of lotteries and waiting lists when the user has admin privileges |  |


### UserActivity

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of all available events retrieved from the database | `DataManager` |
| Allows the user to filter or search events by interest, category, or date | `EventManager` |
| Displays events the user has already joined or is on the waiting list for | `WaitlistManager` |
| Allows the user to select an event to view its full details | `EventDetailsActivity` |
| Provides navigation to the user’s profile page | `ProfileActivity` |
| Refreshes the list of events automatically when updates occur in the database |  |

### EventDetailsActivity

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays detailed information about a specific event, including name, description, date, time, and poster image | `Event` |
| Allows user to join or leave the waiting list for the event | `WaitlistManager` |
| Displays the total number of entrants currently on the waiting list | `DataManager` |
| Allows the user to confirm or decline participation after being selected from the waiting list | `NotificationHandler` |
| Displays the lottery criteria or guidelines set by the organizer | `QRScanner` |
| Allows user to scan or view the event’s QR code to open event details |  |
| Refreshes the event details in real time based on database updates |  |

### ProfileActivity

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays the user's personal information such as name, email, and contact number | `User` |
| Allows the user to edit or update their profile information | `DataManager` |
| Allows the user to delete their profile and all associated data from the system | `NotificationHandler` |
| Allows the user to enable or disable notifications from organizers or admins | `Event` |
| Displays the user's event history, including joined, selected, and declined events |  |
| Saves updated profile information to the database |  |

### OrganizerActivity

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of all events created by the organizer | `Event` |
| Allows the organizer to create a new event by entering details such as title, description, date, time, capacity, and registration period |  `DataManager` |
| Allows the organizer to edit or delete existing events | `ImageHandler` |
| Allows the organizer to upload or change event poster images | `QRScanner` |
| Generates and displays a QR code for each event for easy participant registration | `WaitlistManager` |
| Initiates the lottery draw to randomly select entrants from the waiting list | `NotificationHandler` |
| Displays the list of selected entrants and their confirmation status | `EventManager` |
| Publishes finalized events so entrants can view and join them |  |
| Provides an option to enable or disable geolocation requirement during event creation |  |


### AdminActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays all events, profiles, and uploaded images for admin review | `User` |
| Displays all user and organizer profiles for admin review | `EventManager` |
| Enables the admin to select and remove specific events from the event list | `ImageHandler` |
| Enables the admin to select and remove user or organizer profiles from the profile list | `UserActivity` |
| Displays logs of all notifications sent by organizers to entrants | `NotificationHandler` |
| Allow admin to delete organizers through viewing all events and deleting the organizer associated with the event | `DataManager` |

 ### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Stores event details such as title, description, date, time, capacity, registration start and end dates, and location | `DataManager` |
| Keeps references to the organizer who created the event | `User` |
| Maintains lists of entrants in the waiting list, selected participants, and confirmed attendees | `WaitingListManager` |
| Stores the event poster | `ImageHandler` |
| Generates a unique event ID for tracking and retrieval | `EventManager` |
| Provides event status (open, closed, filled, cancelled) for UI display | `QRScanner` |
| Provides event information to entrants who scan a QR code | `EventDetailsActivity` |
| Updates event data when modified by organizer or admin |  |
| Displays event details to entrants for viewing or sign-up |  |
| Stores flag indicating whether geolocation is required for event registration |  |

### EventManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Creates new events using input from `OrganizerActivity` | `Event` |
| Edits or deletes existing events as requested by organizer or admin | `User` |
| Publishes event information to make it visible for entrants | `DataManager` |
| Closes event registration after the end date or when capacity is filled | `WaitingListManager` |
| Retrieves event details for entrants browsing or scanning QR codes | `QRScanner` |
| Communicates updates between `Event`, `Organizer`, and `DataManager` | `OrganizerActivity` |
| Updates waiting list and participant lists when entrants join or leave | `UserActivity` |
| Validates event details (time conflicts, missing fields) before publishing |  |
| Handles admin-level removal of inappropriate or duplicate events |  |
| Syncs event information with Firebase or other database in real time |  | 
| Exports final list of confirmed entrants in CSV format upon organizer request |  |
| Handles organizer’s choice to enable or disable geolocation for an event |  |
| Verifies user's device geolocation when joining events that require it |  |

### WaitingListManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Manages waiting lists for each event, storing entrants who have expressed interest | `Event` |
| Allows entrants to join or leave the waiting list for an event | `UserActivity` |
| Updates event with selected entrants and remaining waiting list | `EventManager` |
| Notifies selected entrants that they have been chosen to participate | `NotificationHandler` |
| Notifies entrants who were not selected but remain on the waiting list | `DataManager` |
| Handles re-selection if a chosen entrant declines participation |  |
| Tracks current number of entrants on the waiting list for display to users |  |
| Updates the DataManager when any changes occur in the waiting list |  | 

### NotificationHandler

| Responsibilities | Collaborators |
|------------------|---------------|
| Sends notifications to entrants when they are selected or not selected in the lottery | `WaitingListManager` |
| Sends notifications to organizers about entrant acceptances or declines | `Event` |
| Sends admin alerts when an organizer violates policies or an event is flagged | `EventManager` |
| Handles notification preferences (opt-in or opt-out) for entrants | `UserActivity` |
| Displays notifications on the user’s device (lock screen or in-app) | `User` |
| Records all notifications in the system logs for admin review | `EventDetailsActivity` |
| Provides click-through functionality from notification to open event details |  |

### ImageHandler

| Responsibilities | Collaborators |
|------------------|---------------|
| Handles uploading, storing, and retrieving event poster images | `Event` |
| Associates uploaded images with the corresponding event | `EventManager` |
| Allows organizers to update or replace existing event images | `OrganizerActivity` |
| Allows admins to view and remove inappropriate or duplicate images | `AdminActivity` |
| Retrieves images for display in event details screens | `EventDetailsActivity` |
| Deletes associated images when an event or profile is removed | `User` |
| Syncs image references and URLs with database for real-time updates | `DataManager` |
|  | `UserActivity` |

### QRScanner

| Responsibilities | Collaborators |
|------------------|---------------|
| Scans QR codes generated by organizers to access specific event details | `Event` |
| Uses the device camera to detect and decode QR patterns | `UserActivity` |
| Connects the scanned event ID to its corresponding event record in the database | `EventManager` |
| Opens the event details page for entrants to view or join the waiting list | `EventDetailsActivity` |
| Verifies the scanned QR code’s authenticity and validity before fetching event data | `DataManager` |
| Displays an error message if the scanned code is invalid or expired | `OrganizerActivity` |
| Generates new QR codes for organizers when creating or publishing events |  |
| Updates the database with generated QR code data and references |  |

### DataManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Connects the application to the Firebase | `EventManager` |
| Stores and retrieves user, organizer, event, image, and waiting list data | `Event` |
| Updates event and profile information in real time across all modules | `UserActivity` |
| Provides secure authentication and access control for user roles | `User` |
| Manages synchronization of offline and online data | `ImageHandler` |
| Deletes associated data when events, profiles, or images are removed | `OrganizerActivity` |
| Reports database errors or conflicts to the appropriate activity | `AdminActivity` |
| Handles data validation and formatting before saving to the database | `WaitingListManager` |



