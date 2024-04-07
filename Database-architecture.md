\*not implemented yet

\*WIP

The Firestore Firebase contains two collections, `test` (for testing) and `prod` (for production), they both have the same internal layout of sub-collections (each sub collection is inside a document of that name):
|    Collection    |       stored object type         |   document title  |
|------------------|----------------------------------|-------------------|
|     "events"     | `EventDatabaseRepresentation`    |   event ID        |
|    "attendees"   |  `Attendee` and `Organizer`      |   device ID       |
| "administrators" |        `Administrator`           |   username        |
| "qr_links"       | `QRDatabaseEventLink`            |   decoded QR data |
| "geolocations"   | list of `GeoPoint`               |   event ID        |

Clarification for the "qr_codes" collection: if a QR code contains the data abc123, there will be a document in the collection called abc123, that document holds an object with the type of QR code it is (sign in vs see details), and the event ID that it refers to

The Firestore storage contains two root folders, `test` (for testing) and `prod` (for production), they both have the same internal layout of sub-folders:
|    folder   |      stored data    | file name                 |
|-------------|---------------------|---------------------------|
|  "posters"  | Images, of posters  | poster ID                 |
|  "qr_codes" | Images, of qr codes | event ID + QR code index? |
