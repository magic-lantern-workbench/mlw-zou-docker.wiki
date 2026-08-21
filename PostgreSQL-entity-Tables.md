This page defines the **entity** schema, used by episodes, sequences, shots and assets.

# entity Table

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
    "fk_ready_for" FOREIGN KEY (ready_for) REFERENCES task_type(id)
Referenced by:
    TABLE "asset_instance" CONSTRAINT "asset_instance_asset_id_fkey" FOREIGN KEY (asset_id) REFERENCES entity(id)
    TABLE "asset_instance" CONSTRAINT "asset_instance_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
    TABLE "asset_instance_link" CONSTRAINT "asset_instance_link_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
    TABLE "asset_instance" CONSTRAINT "asset_instance_scene_id_fkey" FOREIGN KEY (scene_id) REFERENCES entity(id)
    TABLE "asset_instance" CONSTRAINT "asset_instance_target_asset_id_fkey" FOREIGN KEY (target_asset_id) REFERENCES entity(id)
    TABLE "entity_concept_link" CONSTRAINT "entity_concept_link_entity_in_id_fkey" FOREIGN KEY (entity_in_id) REFERENCES entity(id)
    TABLE "entity_concept_link" CONSTRAINT "entity_concept_link_entity_out_id_fkey" FOREIGN KEY (entity_out_id) REFERENCES entity(id)
    TABLE "entity_link" CONSTRAINT "entity_link_entity_in_id_fkey" FOREIGN KEY (entity_in_id) REFERENCES entity(id)
    TABLE "entity_link" CONSTRAINT "entity_link_entity_out_id_fkey" FOREIGN KEY (entity_out_id) REFERENCES entity(id)
    TABLE "entity" CONSTRAINT "entity_parent_id_fkey" FOREIGN KEY (parent_id) REFERENCES entity(id)
    TABLE "entity" CONSTRAINT "entity_source_id_fkey" FOREIGN KEY (source_id) REFERENCES entity(id)
    TABLE "entity_version" CONSTRAINT "entity_version_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
    TABLE "output_file" CONSTRAINT "output_file_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
    TABLE "output_file" CONSTRAINT "output_file_temporal_entity_id_fkey" FOREIGN KEY (temporal_entity_id) REFERENCES entity(id)
    TABLE "playlist" CONSTRAINT "playlist_episode_id_fkey" FOREIGN KEY (episode_id) REFERENCES entity(id)
    TABLE "subscription" CONSTRAINT "subscription_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
    TABLE "task" CONSTRAINT "task_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
    TABLE "working_file" CONSTRAINT "working_file_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
`````

# entity_type Table

`````
                         Table "public.entity_type"
   Column    |            Type             | Collation | Nullable | Default 
-------------+-----------------------------+-----------+----------+---------
 name        | character varying(30)       |           | not null | 
 short_name  | character varying(20)       |           |          | 
 description | text                        |           |          | 
 archived    | boolean                     |           |          | 
 id          | uuid                        |           | not null | 
 created_at  | timestamp without time zone |           |          | 
 updated_at  | timestamp without time zone |           |          | 
Indexes:
    "entity_type_pkey" PRIMARY KEY, btree (id)
    "ix_entity_type_name" UNIQUE, btree (name)
Referenced by:
    TABLE "asset_instance" CONSTRAINT "asset_instance_entity_type_id_fkey" FOREIGN KEY (entity_type_id) REFERENCES entity_type(id)
    TABLE "entity" CONSTRAINT "entity_entity_type_id_fkey" FOREIGN KEY (entity_type_id) REFERENCES entity_type(id)
    TABLE "project_asset_type_link" CONSTRAINT "project_asset_type_link_asset_type_id_fkey" FOREIGN KEY (asset_type_id) REFERENCES entity_type(id)
    TABLE "project_template_asset_type_link" CONSTRAINT "project_template_asset_type_link_asset_type_id_fkey" FOREIGN KEY (asset_type_id) REFERENCES entity_type(id)
    TABLE "task_type_asset_type_link" CONSTRAINT "task_type_asset_type_link_asset_type_id_fkey" FOREIGN KEY (asset_type_id) REFERENCES entity_type(id)
`````