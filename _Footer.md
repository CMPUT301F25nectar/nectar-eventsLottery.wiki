### User

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Represents an entrant in the system; stores personal details such as name, email, and optional phone number. | `Event`, `WaitingListManager`, `DatabaseManager` |
| Allows user to join or leave an event waiting list. | `Event`, `WaitingListManager` |
| Manages user profile — view, update, or delete account information. | `DatabaseManager` |
| Receives notifications when selected or not selected in the lottery draw. | `NotificationManager` |
| Allows toggling notification preferences on/off. | `NotificationManager` |
| Scans QR codes to access specific event details. | `QRCodeManager` |
| Views event details and confirms or declines participation when selected. | `Event`, `WaitingListManager` |
