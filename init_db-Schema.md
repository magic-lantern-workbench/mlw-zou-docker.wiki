The schema initialized by zou init-db organizes visual effects and animation workflows into clear table blocks.

# Core Tracking Tables

## projects

This table represents the root production container for an entry.

* _id_: UUID / Primary Key
* _name_: String (The public-facing name of the film or show)
* _code_: String (Short identifier, e.g., "M3Y")
* _status_: String (e.g., active, archived)
* _data_: JSONB (Stores variable metadata and framerates)

## episodes / sequences / shots

These handling structures manage nested narrative content.

* _id_: UUID / Primary Key
* _name_: String (e.g., "sq010", "sh020")
* _project_id_: Foreign Key linking to projects.id
*_ parent_id_: Foreign Key (self-referencing logic for episodes or sequences containing downstream shots)
* _frame_in / frame_out_: Integer (Determines start/end frames for shots)

## assets

Manages the reusable 3D or 2D properties built for production.

* _id_: UUID / Primary Key
* _name_: String (e.g., "MainCharacter_Hero")
* _project_id_: Foreign Key linking to projects.id
* _asset_type_id_: Foreign Key linking to a categorization table (e.g., Character, Prop, Environment)