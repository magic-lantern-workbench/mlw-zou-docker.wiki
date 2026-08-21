This page defines the PostgreSQL project table fields.

# project Table

`````
                                      Table "public.project"
              Column               |            Type             | Collation | Nullable | Default 
------------------------------------+-----------------------------+-----------+----------+---------
 name                               | character varying(80)       |           | not null | 
 code                               | character varying(80)       |           |          | 
 description                        | text                        |           |          | 
 shotgun_id                         | integer                     |           |          | 
 file_tree                          | jsonb                       |           |          | 
 data                               | jsonb                       |           |          | 
 has_avatar                         | boolean                     |           |          | 
 fps                                | character varying(10)       |           |          | 
 ratio                              | character varying(10)       |           |          | 
 resolution                         | character varying(12)       |           |          | 
 production_type                    | character varying(20)       |           |          | 
 production_style                   | character varying(255)      |           | not null | 
 start_date                         | date                        |           |          | 
 end_date                           | date                        |           |          | 
 man_days                           | integer                     |           |          | 
 nb_episodes                        | integer                     |           |          | 
 episode_span                       | integer                     |           |          | 
 max_retakes                        | integer                     |           |          | 
 is_clients_isolated                | boolean                     |           |          | 
 is_preview_download_allowed        | boolean                     |           |          | 
 is_set_preview_automated           | boolean                     |           |          | 
 homepage                           | character varying(80)       |           |          | 
 is_publish_default_for_artists     | boolean                     |           |          | 
 hd_bitrate_compression             | integer                     |           |          | 
 ld_bitrate_compression             | integer                     |           |          | 
 project_status_id                  | uuid                        |           |          | 
 default_preview_background_file_id | uuid                        |           |          | 
 from_schedule_version_id           | uuid                        |           |          | 
 id                                 | uuid                        |           | not null | 
 created_at                         | timestamp without time zone |           |          | 
 updated_at                         | timestamp without time zone |           |          | 
 is_bot_collaboration_enabled       | boolean                     |           |          | false
 is_single_preview_per_revision     | boolean                     |           |          | false
 revision_padding                   | integer                     |           | not null | 0
 is_frame_in_numbering              | boolean                     |           |          | false
Indexes:
    "project_pkey" PRIMARY KEY, btree (id)
    "ix_project_default_preview_background_file_id" btree (default_preview_background_file_id)
    "ix_project_from_schedule_version_id" btree (from_schedule_version_id)
    "ix_project_name" UNIQUE, btree (name)
    "ix_project_project_status_id" btree (project_status_id)
Foreign-key constraints:
    "project_default_preview_background_file_id_fkey" FOREIGN KEY (default_preview_background_file_id) REFERENCES preview_background_file(id)
    "project_from_schedule_version_id_fkey" FOREIGN KEY (from_schedule_version_id) REFERENCES production_schedule_version(id)
    "project_project_status_id_fkey" FOREIGN KEY (project_status_id) REFERENCES project_status(id)
Referenced by:
    TABLE "api_event" CONSTRAINT "api_event_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "budget" CONSTRAINT "budget_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "entity" CONSTRAINT "entity_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "metadata_descriptor" CONSTRAINT "metadata_descriptor_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "milestone" CONSTRAINT "milestone_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "playlist" CONSTRAINT "playlist_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "production_schedule_version" CONSTRAINT "production_schedule_version_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "project_asset_type_link" CONSTRAINT "project_asset_type_link_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "project_person_link" CONSTRAINT "project_person_link_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "project_preview_background_file_link" CONSTRAINT "project_preview_background_file_link_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "project_status_automation_link" CONSTRAINT "project_status_automation_link_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "project_task_status_link" CONSTRAINT "project_task_status_link_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "project_task_type_link" CONSTRAINT "project_task_type_link_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "schedule_item" CONSTRAINT "schedule_item_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "search_filter_group" CONSTRAINT "search_filter_group_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "search_filter" CONSTRAINT "search_filter_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    TABLE "task" CONSTRAINT "task_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
`````