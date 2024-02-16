**Event Classes**
-------------
Event 
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store individual event data  | EventList  |
| Store organisers and attendees | EventDB |
| Display event information  |  |
----------
EventList
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store list of events | Event  |
| Add/Remove events from list  |  |
| Organize events based on time and location  |   |
---------
EventDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connect to firestore DB   | Event  |
| Add/Remove events from firestore DB | FullDBCollection |