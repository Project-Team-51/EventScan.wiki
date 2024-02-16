## **Event Classes**

Event 
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store individual event data  | EventList  |
| Store organizers and attendees | EventDB |
| Store QRCode  | QRCode |
| Display event information  | AttendeeList |
| | Admin |

EventList
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store list of events | Event  |
| Remove events from list  | Admin |
| Organize events based on time and location  |   |

EventDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connect to firestore DB   | Event  |
| Add events from firestore DB | Admin |
| Remove events from firestore DB  | |

## **Attendees**
Attendee
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store individual's name   | AttendeeList |
| Store individual's phone number | AttendeeDB |
| Store individual's email | |
| Store individual's bio | |
| Store individual's check-in status | |

AttendeeList
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Maintain a list of all users  | Attendee  |
| Add users from list | Organizer|
| Remove users from list | Admin |
| Organize list based on user's role  | |

AttendeeDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to Firebase | Attendee |
| Add attendee information | Admin |
| Remove attendee information |  |

## **Organizers**
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Create a randomly generated QR Code for event | QRGenerator |
| View attendee list | AttendeeList |
| Store individual's name  | OrganizerDB |
| Store individual's phone number |  |
| Store individual's email | |
| Store individual's bio | |
| Store individual's profile picture | |

OrganizerDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to Firebase | Organizer |
| Add organizer information | Admin |
| Remove organizer information | |

## **Administrator**
Admin
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Edit/Delete events | Event |
| Delete organizer and attendee profiles| Organizer |
| Access profile information | Attendee |
| Access images | |

## **QR Scannable Codes**

QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects code to event | Attendee |
|  | Event |
|  | Scanner |

QRGenerator
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Generate a QRCode for events | QRCode |
|  | Organizer|

Scanner
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Check QRCode | Event |
| Change attendee check-in status| Attendee |

Geolocation
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Shows where the QR the check in is located | QRCode |

## **Images**

Image
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store image information for events | Event |
| Store image information for organizers | Organizer |

ImageDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connect to Firebase | Image |
| Add images from DB | Admin |
| Remove images from DB | |