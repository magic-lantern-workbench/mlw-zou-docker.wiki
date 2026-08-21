This page defines the **entity** table, used by sequences, shots and.

`````
                              Table "public.entity"
       Column       |            Type             | Collation | Nullable | Default 
--------------------+-----------------------------+-----------+----------+---------
 id                 | uuid                        |           | not null | 
 name               | character varying(160)      |           | not null | 
 code               | character varying(160)      |           |          | 
 description        | text                        |           |          | 
 shotgun_id         | integer                     |           |          | 
 canceled           | boolean                     |           |          | 
 nb_frames          | integer                     |           |          | 
 nb_entities_out    | integer                     |           |          | 
 is_casting_standby | boolean                     |           |          | 
 is_shared          | boolean                     |           | not null | false
 status             | character varying(255)      |           | not null | 
 project_id         | uuid                        |           | not null | 
 entity_type_id     | uuid                        |           | not null | 
 parent_id          | uuid                        |           |          | 
 source_id          | uuid                        |           |          | 
 preview_file_id    | uuid                        |           |          | 
 data               | jsonb                       |           |          | 
 ready_for          | uuid                        |           |          | 
 created_by         | uuid                        |           |          | 
 created_at         | timestamp without time zone |           |          | 
 updated_at         | timestamp without time zone |           |          | 
Indexes:
    "entity_pkey" PRIMARY KEY, btree (id)
    "entity_uc" UNIQUE CONSTRAINT, btree (name, project_id, entity_type_id, parent_id)
    "ix_entity_entity_type_id" btree (entity_type_id)
    "ix_entity_entity_type_parent" btree (entity_type_id, parent_id)
    "ix_entity_entity_type_project" btree (entity_type_id, project_id)
    "ix_entity_parent_id" btree (parent_id)
    "ix_entity_project_id" btree (project_id)
    "ix_entity_project_type_status" btree (project_id, entity_type_id, status)
    "ix_entity_source_id" btree (source_id)
    "ix_entity_status" btree (status)
Foreign-key constraints:
    "entity_created_by_fkey" FOREIGN KEY (created_by) REFERENCES person(id)
    "entity_entity_type_id_fkey" FOREIGN KEY (entity_type_id) REFERENCES entity_type(id)
    "entity_parent_id_fkey" FOREIGN KEY (parent_id) REFERENCES entity(id)
    "entity_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    "entity_source_id_fkey" FOREIGN KEY (source_id) REFERENCES entity(id)
    "fk_main_preview" FOREIGN KEY (preview_file_id) REFERENCES preview_file(id)
