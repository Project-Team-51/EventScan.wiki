\*not implemented yet

\*WIP

The Firestore Firebase contains two collections, `test` (for testing) and `prod` (for production), they both have the same internal layout of sub-collections:
|    Collection    |       stored object type      | document title |
|------------------|-------------------------------|----------------|
|     "events"     | `EventDatabaseRepresentation` |   event ID     |
|    "attendees"   |  `Attendee` and `Organizer`   |   device ID    |
| "administrators" |        `Administrator`        |   username     |


The Firestore storage contains two root folders, `test` (for testing) and `prod` (for production), they both have the same internal layout of sub-folders:
|    folder   |      stored data    | file name                 |
|-------------|---------------------|---------------------------|
|  "posters"  | Images, of posters  | poster ID                 |
|  "qr_codes" | Images, of qr codes | event ID + QR code index? |
