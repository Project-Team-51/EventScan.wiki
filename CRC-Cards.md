## **Event Classes**

Event 
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store individual event data  | EventList  |
| Store organisers and attendees | EventDB |
| Store QRCode  | QRCode |
| Display event information  |  |

EventList
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store list of events | Event  |
| Add/Remove events from list  |  |
| Organize events based on time and location  |   |

EventDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connect to firestore DB   | Event  |
| Add/Remove events from firestore DB | |

## **Attendees**
Attendee
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store individual's name   | AttendeeList |
| Store individual's phone number | AttendeeDB |
| Store individual's email | |
| Store individual's bio | |
| Store individual's check-in status | |

AttendeesList
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Maintain a list of all users  | Attendee  |
| Add/Remove users from list | Attendee |
| Organize list based on user's role  | |

AttendeeDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to Firebase | Attendee |
| Add/Remove attendee information | |
|  | |

## **QR Scannable Codes**

QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to Firebase | Attendee |
| Add/Remove attendee information | |
|  | |

QRGenerator
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Generate a QRCode for events | QRCode |
|  | Organizer|
|  | |

Scanner
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Check QRCode | Event |
| Change attendee check-in status| Attendee |
|  | |