### User

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Keeps personal details such as name, email, device id and phone number | `DataManager` |
| Allows users to enable or disable event notifications | `NotificationHandler`, `UserActivity` |
| Maintains user preferences such as notification and accessibility settings| `NotificationHandler`, `DataManager` |
| Updates profile details or deletes account when requested | `DataManager` |
| Retrieves saved preferences when the user logs in or the app launches | `DataManager` |
| Keeps record of joined events and waitlist status | `Event`, `WaitlistManager` |
| Receives and stores notifications when selected or not selected in the lottery draw | `NotificationHandler` |
| Provides device location when joining an event that requires geolocation | `UserActivity`, `EventManager` |
| Creates, edits, publishes, or deletes events when the user has organizer privileges | `EventManager`, `OrganizerActivity` |
| Uploads and manages event posters when the user has organizer privileges | `ImageHandler`, `OrganizerActivity` |
| Manages entrant lists and performs lottery draws when the user has organizer privileges | `WaitlistManager`, `OrganizerActivity` |
| Views, reviews, and removes events, users, or images when the user has admin privileges | `EventManager`, `DataManager`, `ImageHandler`, `AdminActivity` |
| Reviews notifications and system logs when the user has admin privileges | `NotificationHandler`, `LogManager`, `AdminActivity` |
| Oversees fairness of lotteries and waiting lists when the user has admin privileges | `WaitlistManager`, `EventManager`, `AdminActivity` |


### UserActivity

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of all available events retrieved from the database | `DataManager` |
| Allows the user to filter or search events by interest, category, or date | `EventManager` |
| Displays events the user has already joined or is on the waiting list for | `WaitlistManager` |
| Allows the user to select an event to view its full details | `EventDetailsActivity` |
| Provides navigation to the user’s profile page | `ProfileActivity` |
| Refreshes the list of events automatically when updates occur in the database | `DataManager` |

### EventDetailsActivity

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays detailed information about a specific event, including name, description, date, time, and poster image | `Event`, `DataManager` |
| Allows user to join or leave the waiting list for the event | `WaitlistManager` |
| Displays the total number of entrants currently on the waiting list | `WaitlistManager` |
| Allows the user to confirm or decline participation after being selected from the waiting list | `WaitlistManager`, `NotificationHandler` |
| Displays the lottery criteria or guidelines set by the organizer | `Event` |
| Allows user to scan or view the event’s QR code to open event details | `QRScanner` |
| Refreshes the event details in real time based on database updates | `DataManager` |

### ProfileActivity

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays the user's personal information such as name, email, and contact number | `User`, `DataManager` |
| Allows the user to edit or update their profile information | `User`, `DataManager` |
| Allows the user to delete their profile and all associated data from the system | `User`, `DataManager` |
| Allows the user to enable or disable notifications from organizers or admins | `NotificationHandler` |
| Displays the user's event history, including joined, selected, and declined events | `Event`, `DataManager` |
| Saves updated profile information to the database | `DataManager` |

### Organizer

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Keeps organizer information such as name, contact email, and organization details | `DataManager` |
| Creates, edits, and deletes events within the system | `Event`, `DataManager` |
| Defines event details including title, description, date, time, capacity, and registration window | `Event` |
| Initiates and manages the lottery draw for selecting entrants from the waiting list | `WaitlistManager` |
| Publishes created events and makes them available for entrants to view | `EventManager` |
| Uploads and updates event poster images | `ImageHandler` |
| Generates event QR codes for sharing and registration access | `QRScanner` |

### OrganizerActivity

| **Responsibilities** | **Collaborators** |
|-----------------------|-------------------|
| Displays a list of all events created by the organizer | `Event`, `DataManager` |
| Allows the organizer to create a new event by entering details such as title, description, date, time, capacity, and registration period | `Event`, `DataManager` |
| Allows the organizer to edit or delete existing events | `Event`, `DataManager` |
| Allows the organizer to upload or change event poster images | `ImageHandler` |
| Generates and displays a QR code for each event for easy participant registration | `QRScanner` |
| Initiates the lottery draw to randomly select entrants from the waiting list | `WaitlistManager` |
| Displays the list of selected entrants and their confirmation status | `WaitlistManager`, `NotificationHandler` |
| Publishes finalized events so entrants can view and join them | `EventManager`, `DataManager` |
| Provides an option to enable or disable geolocation requirement during event creation | `EventManager`, `Event` |


### Admin

| Responsibilities | Collaborators |
|------------------|---------------|
| Keeps admin account information such as name, email, and access privileges | `DataManager` |
| Reviews, verifies, and approves organizer accounts and their events before publication | `EventManager`, `Organizer` |
| Monitors all ongoing events and waiting lists for fairness and compliance | `WaitlistManager`, `Event` |
| Removes inappropriate or duplicate events if necessary | `EventManager` |
| Manages and updates global application policies and rules | `DataManager` |
| Oversees system notifications or alerts for rule violations | `NotificationHandler` |
| Has read-only access to entrant data for audit purposes | `Entrant`, `DataManager` |

### AdminActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays all events, profiles, and uploaded images for admin review | `Admin`, `EventManager`, `ImageHandler`, `Data Manager` |
| Displays all user and organizer profiles for admin review | `Admin`, `UserManager` |
| Enables the admin to select and remove specific events from the event list | `Admin`, `EventManager` |
| Enables the admin to select and remove user or organizer profiles from the profile list | `Admin`, `UserManager` |
| Displays logs of all notifications sent by organizers to entrants | `Admin`, `NotificationHandler` |

 ### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Stores event details such as title, description, date, time, capacity, registration start and end dates, and location | `DataManager` |
| Keeps references to the organizer who created the event | `Organizer` |
| Maintains lists of entrants in the waiting list, selected participants, and confirmed attendees | `WaitingListManager` |
| Stores the event poster | `ImageManager` |
| Generates a unique event ID for tracking and retrieval | `DataManager` |
| Provides event status (open, closed, filled, cancelled) for UI display | `EventManager` |
| Provides event information to entrants who scan a QR code | `QRScanner` |
| Updates event data when modified by organizer or admin | `EventManager`, `Admin` |
| Displays event details to entrants for viewing or sign-up | `EventActivity` |
| Stores flag indicating whether geolocation is required for event registration | `EventManager` |

### EventManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Creates new events using input from `OrganizerActivity` | `Event`, `DataManager` |
| Edits or deletes existing events as requested by organizer or admin | `Organizer`, `Admin`, `Event` |
| Publishes event information to make it visible for entrants | `DataManager`, `Event` |
| Closes event registration after the end date or when capacity is filled | `Event`, `WaitingListManager` |
| Retrieves event details for entrants browsing or scanning QR codes | `Event`, `QRScanner` |
| Communicates updates between `Event`, `Organizer`, and `DataManager` | `DataManager`, `Organizer` |
| Updates waiting list and participant lists when entrants join or leave | `WaitingListManager`, `Event` |
| Validates event details (time conflicts, missing fields) before publishing | `OrganizerActivity` |
| Handles admin-level removal of inappropriate or duplicate events | `Admin` |
| Syncs event information with Firebase or other database in real time | `DataManager` | 
| Exports final list of confirmed entrants in CSV format upon organizer request | `DataManager`, `OrganizerActivity` |
| Handles organizer’s choice to enable or disable geolocation for an event | `OrganizerActivity`, `Event` |
| Verifies user's device geolocation when joining events that require it | `UserActivity`, `DataManager` |

### WaitingListManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Manages waiting lists for each event, storing entrants who have expressed interest | `Event`, `DataManager` |
| Allows entrants to join or leave the waiting list for an event | `UserActivity`, `Event` |
| Updates event with selected entrants and remaining waiting list | `EventManager` |
| Notifies selected entrants that they have been chosen to participate | `NotificationHandler` |
| Notifies entrants who were not selected but remain on the waiting list | `NotificationHandler` |
| Handles re-selection if a chosen entrant declines participation | `NotificationHandler`, `Event` |
| Tracks current number of entrants on the waiting list for display to users | `Event`, `UserActivity` |
| Updates the DataManager when any changes occur in the waiting list | `DataManager` | 

### NotificationHandler

| Responsibilities | Collaborators |
|------------------|---------------|
| Sends notifications to entrants when they are selected or not selected in the lottery | `WaitingListManager`, `User` |
| Sends notifications to organizers about entrant acceptances or declines | `Organizer`, `Event` |
| Sends admin alerts when an organizer violates policies or an event is flagged | `Admin`, `EventManager` |
| Handles notification preferences (opt-in or opt-out) for entrants | `User`, `UserActivity` |
| Displays notifications on the user’s device (lock screen or in-app) | `UserActivity` |
| Records all notifications in the system logs for admin review | `LogManager` |
| Provides click-through functionality from notification to open event details | `EventActivity`, `UserActivity` |

### ImageHandler

| Responsibilities | Collaborators |
|------------------|---------------|
| Handles uploading, storing, and retrieving event poster images | `Event`, `DataManager` |
| Associates uploaded images with the corresponding event | `EventManager`, `Organizer` |
| Allows organizers to update or replace existing event images | `OrganizerActivity`, `Event` |
| Allows admins to view and remove inappropriate or duplicate images | `AdminActivity`, `Admin` |
| Retrieves images for display in event details screens | `EventActivity`, `UserActivity` |
| Deletes associated images when an event or profile is removed | `Admin`, `Organizer`, `DataManager` |
| Syncs image references and URLs with database for real-time updates | `DataManager` |

### QRScanner

| Responsibilities | Collaborators |
|------------------|---------------|
| Scans QR codes generated by organizers to access specific event details | `Event`, `EventManager` |
| Uses the device camera to detect and decode QR patterns | `UserActivity` |
| Connects the scanned event ID to its corresponding event record in the database | `DataManager`, `EventManager` |
| Opens the event details page for entrants to view or join the waiting list | `UserActivity`, `EventActivity` |
| Verifies the scanned QR code’s authenticity and validity before fetching event data | `DataManager` |
| Displays an error message if the scanned code is invalid or expired | `UserActivity` |
| Generates new QR codes for organizers when creating or publishing events | `OrganizerActivity`, `EventManager` |
| Updates the database with generated QR code data and references | `DataManager` |

### DataManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Connects the application to the Firebase | `EventManager`, `UserActivity`, `OrganizerActivity`, `AdminActivity` |
| Stores and retrieves user, organizer, event, image, and waiting list data | `Event`, `User`, `ImageManager`, `WaitingListManager` |
| Updates event and profile information in real time across all modules | `EventManager`, `UserManager` |
| Provides secure authentication and access control for user roles | `User`, `Organizer`, `Admin` |
| Manages synchronization of offline and online data | `Event`, `ImageManager` |
| Deletes associated data when events, profiles, or images are removed | `Admin`, `Organizer`, `ImageManager` |
| Reports database errors or conflicts to the appropriate activity | `UserActivity`, `AdminActivity` |
| Handles data validation and formatting before saving to the database | `EventManager`, `OrganizerActivity` |



