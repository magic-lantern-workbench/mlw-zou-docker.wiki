The schema initialized by **zou init-db** organizes visual effects and animation workflows into clear table blocks.

## Table of Contents

* [Overview](#overview)
  * [Core Schema Components](#core-schema-components)
* [Core Tracking Tables](#core-tracking-tables)
  * [projects](#projects)
    * [projects REST API](#projects-rest-api)
  * [episodes / sequences / shots](#episodes--sequences--shots)
    * [shots REST API](#shots-rest-api)
  * [assets](#assets)
    * [assets REST API](#assets-rest-api)
* [Task Management & Status Tables](#task-management--status-tables)
  * [tasks](#tasks)
    * [tasks REST API](#tasks-rest-api)
  * [task_statuses](#task_statuses)

# Overview

The **zou init-db** command (part of the [Kitsu API Documentation](https://zou.cg-wire.com/) for CGWire's Zou) initializes the PostgreSQL database schema using Flask-Migrate and Alembic. It sets up roughly 50 SQLAlchemy models representing production tracking entities like projects, shots, assets, tasks, and users.

## Core Schema Components

* _Entities & Hierarchy_: Polymorphic entity tables handle assets, shots, sequences, and episodes under projects.
* _Production Tracking_: Tables for tasks, task statuses, casting, and departments.
* _User Management_: Tables for users, persons, and permission roles.
* _Versioning_: Controlled via Alembic migration scripts located in the migrations/ directory.

# Core Tracking Tables

Here is a quick, high-level overview of the init_db  tables.

>[!Note]
> The full list of tables may be found on the [PostgreSQL Schema Tables](https://github.com/magic-lantern-workbench/mlw-zou-docker/wiki/PostgreSQL-Schema-Tables) wiki page..

## projects

This table represents the root production container for an entry.

* _id_: UUID / Primary Key
* _name_: String (The public-facing name of the film or show)
* _code_: String (Short identifier, e.g., "M3Y")
* _status_: String (e.g., active, archived)
* _data_: JSONB (Stores variable metadata and framerates)

>[!Note]
> The project table definition may be found on the [PostgreSQL project Table](https://github.com/magic-lantern-workbench/mlw-zou-docker/wiki/PostgreSQL-project-Table) wiki page.

### projects REST API

Kitsu Online Reference: https://api-docs.kitsu.cloud/group/endpoint-projects.

## episodes / sequences / shots

These handling structures manage nested narrative content.

* _id_: UUID / Primary Key
* _name_: String (e.g., "sq010", "sh020")
* _project_id_: Foreign Key linking to projects.id
*_ parent_id_: Foreign Key (self-referencing logic for episodes or sequences containing downstream shots)
* _frame_in / frame_out_: Integer (Determines start/end frames for shots)

>[!Note]
> The entity table definition may be found on the [PostgreSQL entity Table](https://github.com/magic-lantern-workbench/mlw-zou-docker/wiki/PostgreSQL-entity-Table) wiki page.

### shots REST API

The Kitsu REST API for episodes, sequences and shots are all found at: https://api-docs.kitsu.cloud/group/endpoint-shots.

## assets

Manages the reusable 3D or 2D properties built for production.

* _id_: UUID / Primary Key
* _name_: String (e.g., "MainCharacter_Hero")
* _project_id_: Foreign Key linking to projects.id
* _asset_type_id_: Foreign Key linking to a categorization table (e.g., Character, Prop, Environment

>[!Note]
> Assets use the entity tables as well as asset tables. See the [PostgreSQL asset Tables](https://github.com/magic-lantern-workbench/mlw-zou-docker/wiki/PostgreSQL-asset-Tables) wiki page for additional information.

## assets REST API

Kitsu Online Reference: https://api-docs.kitsu.cloud/group/endpoint-assets.

# Task Management & Status Tables

## tasks

The central link connecting entities to their state of completion.

* _id_: UUID / Primary Key
* _project_id_: Foreign Key linking to projects.
* _identity_id_: Foreign Key linking polymorphically to an asset, shot, or sequence
* _task_type_id_: Foreign Key mapping to pipeline disciplines (e.g., Modeling, Animation, Compositing)
* _task_status_id_: Foreign Key mapping to current execution states
* _assignee_id_: Foreign Key mapping to the active artist working the task

>[!Note]
> More information on the task PostgreSQL table may be found at [PostgreSQL task Table](https://github.com/magic-lantern-workbench/mlw-zou-docker/wiki/PostgreSQL-task-Tables#task-table).

### tasks REST API

Kitsu Online Reference: https://api-docs.kitsu.cloud/group/endpoint-tasks

## task_statuses

Provides the pipeline color and progress metrics.

* _id_: UUID / Primary Key
* _name_: String (e.g., "Todo", "WIP", "Review", "Approved")
* _color_: String (Hex value representation used across Kitsu panels)

# Identity & Collaboration Tables

## persons

Stores personal and workspace identities for studio tracking.

* _id_: UUID / Primary Key
* _first_name_ / _last_name_: String
* _email_: String (Unique handle)
* _role_: String (Determines platform scope: Admin, Studio Manager, Artist)
* _active_: Boolean (Toggles studio directory access)

## comments / preview_files

Manages review feedback histories.

* _id_: UUID / Primary Key
* _task_id_: Foreign Key linking to tasks.
* _idperson_id_: Foreign Key linking to persons.id (The author)
* _text_: Text (Markdown format feedback)
* _path_: String (Filepath destinations for uploaded playback reviews)

# Professional SQL Canvas (DBML)

If you prefer a traditional database layout tool with tables, data types, and primary key lines, go to [dbdiagram.io](https://dbdiagram.io/). You can use their editor instantly without logging in. Paste this standard DBML code into their left panel:

`````
Table projects {
  id uuid [pk]
  name string
  code string
  status string
  data jsonb
}

Table episodes {
  id uuid [pk]
  project_id uuid [ref: > projects.id]
  name string
}

Table sequences {
  id uuid [pk]
  project_id uuid [ref: > projects.id]
  parent_id uuid [ref: > episodes.id]
  name string
}

Table shots {
  id uuid [pk]
  project_id uuid [ref: > projects.id]
  parent_id uuid [ref: > sequences.id]
  name string
  frame_in int
  frame_out int
}

Table assets {
  id uuid [pk]
  project_id uuid [ref: > projects.id]
  asset_type_id uuid [ref: > asset_types.id]
  name string
}

Table asset_types {
  id uuid [pk]
  name string
}

Table tasks {
  id uuid [pk]
  project_id uuid [ref: > projects.id]
  entity_id uuid
  task_type_id uuid [ref: > task_types.id]
  task_status_id uuid [ref: > task_statuses.id]
  assignee_id uuid [ref: > persons.id]
}

Table task_types {
  id uuid [pk]
  name string
}

Table task_statuses {
  id uuid [pk]
  name string
  color string
}

Table persons {
  id uuid [pk]
  first_name string
  last_name string
  email string
  role string
  active boolean
}

Table comments {
  id uuid [pk]
  task_id uuid [ref: > tasks.id]
  person_id uuid [ref: > persons.id]
  text text
}

Table preview_files {
  id uuid [pk]
  comment_id uuid [ref: > comments.id]
  path string
}
`````