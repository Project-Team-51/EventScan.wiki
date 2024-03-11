\*not implemented yet

\*WIP

The Firestore database contains two collections, `test` (for testing) and `prod` (for production), they both have the same internal layout of sub-collections:
- events (stores `EventDatabaseRepresentation` objects, referenced by event ID)
- attendees (stores `Attendee` and `Organizer` objects, referenced by device ID)
- administrators (stores `Administrator` objects, referenced by ???)