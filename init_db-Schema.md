The schema initialized by zou init-db organizes visual effects and animation workflows into clear table blocks.

# Core Tracking Tables

## projects

This table represents the root production container for an entry.

* id: UUID / Primary Key
* name: String (The public-facing name of the film or show)
* code: String (Short identifier, e.g., "M3Y")
* status: String (e.g., active, archived)
* data: JSONB (Stores variable metadata and framerates)