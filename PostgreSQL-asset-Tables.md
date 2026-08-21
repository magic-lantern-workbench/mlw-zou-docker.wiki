This page identifies the tables used for Kitsu assets.

# asset_instance Table


`````
                         Table "public.asset_instance"
     Column      |            Type             | Collation | Nullable | Default 
-----------------+-----------------------------+-----------+----------+---------
 asset_id        | uuid                        |           | not null | 
 name            | character varying(80)       |           |          | 
 number          | integer                     |           |          | 
 description     | character varying(200)      |           |          | 
 active          | boolean                     |           |          | 
 data            | jsonb                       |           |          | 
 scene_id        | uuid                        |           |          | 
 target_asset_id | uuid                        |           |          | 
 entity_id       | uuid                        |           |          | 
 entity_type_id  | uuid                        |           |          | 
 id              | uuid                        |           | not null | 
 created_at      | timestamp without time zone |           |          | 
 updated_at      | timestamp without time zone |           |          | 
Indexes:
    "asset_instance_pkey" PRIMARY KEY, btree (id)
    "asset_instance_uc" UNIQUE CONSTRAINT, btree (asset_id, target_asset_id, scene_id, number)
    "ix_asset_instance_asset_id" btree (asset_id)
    "ix_asset_instance_scene_id" btree (scene_id)
    "ix_asset_instance_target_asset_id" btree (target_asset_id)
Foreign-key constraints:
    "asset_instance_asset_id_fkey" FOREIGN KEY (asset_id) REFERENCES entity(id)
    "asset_instance_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
    "asset_instance_entity_type_id_fkey" FOREIGN KEY (entity_type_id) REFERENCES entity_type(id)
    "asset_instance_scene_id_fkey" FOREIGN KEY (scene_id) REFERENCES entity(id)
    "asset_instance_target_asset_id_fkey" FOREIGN KEY (target_asset_id) REFERENCES entity(id)
Referenced by:
    TABLE "asset_instance_link" CONSTRAINT "asset_instance_link_asset_instance_id_fkey" FOREIGN KEY (asset_instance_id) REFERENCES asset_instance(id)
    TABLE "output_file" CONSTRAINT "output_file_asset_instance_id_fkey" FOREIGN KEY (asset_instance_id) REFERENCES asset_instance(id)
`````