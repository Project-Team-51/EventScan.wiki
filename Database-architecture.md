\*not implemented yet

\*WIP

The Firestore Firebase contains two collections, `test` (for testing) and `prod` (for production), they both have the same internal layout of sub-collections:
- events (stores `EventDatabaseRepresentation` objects, document title: event ID)
- attendees (stores `Attendee` and `Organizer` objects, document title: device ID)
- administrators (stores `Administrator` objects,       document title: username)


The Firestore storage contains two root folders, `test` (for testing) and `prod` (for production), they both have the same internal layout of sub-folders:
- posters (stores poster images,  document title: poster ID
- QRCodes (stores QR code images, document title: event ID + QR code index?)