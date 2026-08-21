This page identifies the tables used for Kistsu tasks.

# task Table

`````
                                Table "public.task"
        Column        |            Type             | Collation | Nullable | Default 
----------------------+-----------------------------+-----------+----------+---------
 name                 | character varying(80)       |           | not null | 
 description          | text                        |           |          | 
 priority             | integer                     |           |          | 
 difficulty           | integer                     |           | not null | 3
 duration             | double precision            |           |          | 
 estimation           | double precision            |           |          | 
 completion_rate      | integer                     |           |          | 
 retake_count         | integer                     |           |          | 
 sort_order           | integer                     |           |          | 
 start_date           | timestamp without time zone |           |          | 
 due_date             | timestamp without time zone |           |          | 
 real_start_date      | timestamp without time zone |           |          | 
 end_date             | timestamp without time zone |           |          | 
 done_date            | timestamp without time zone |           |          | 
 last_comment_date    | timestamp without time zone |           |          | 
 nb_assets_ready      | integer                     |           |          | 
 data                 | jsonb                       |           |          | 
 nb_drawings          | integer                     |           |          | 
 shotgun_id           | integer                     |           |          | 
 last_preview_file_id | uuid                        |           |          | 
 project_id           | uuid                        |           |          | 
 task_type_id         | uuid                        |           |          | 
 task_status_id       | uuid                        |           |          | 
 entity_id            | uuid                        |           |          | 
 assigner_id          | uuid                        |           |          | 
 id                   | uuid                        |           | not null | 
 created_at           | timestamp without time zone |           |          | 
 updated_at           | timestamp without time zone |           |          | 
Indexes:
    "task_pkey" PRIMARY KEY, btree (id)
    "ix_task_assigner_id" btree (assigner_id)
    "ix_task_entity_id" btree (entity_id)
    "ix_task_entity_project" btree (entity_id, project_id)
    "ix_task_project_id" btree (project_id)
    "ix_task_task_status_id" btree (task_status_id)
    "ix_task_task_type_id" btree (task_type_id)
    "task_uc" UNIQUE CONSTRAINT, btree (name, project_id, task_type_id, entity_id)
Check constraints:
    "check_difficulty" CHECK (difficulty > 0 AND difficulty < 6)
Foreign-key constraints:
    "task_assigner_id_fkey" FOREIGN KEY (assigner_id) REFERENCES person(id)
    "task_entity_id_fkey" FOREIGN KEY (entity_id) REFERENCES entity(id)
    "task_project_id_fkey" FOREIGN KEY (project_id) REFERENCES project(id)
    "task_task_status_id_fkey" FOREIGN KEY (task_status_id) REFERENCES task_status(id)
    "task_task_type_id_fkey" FOREIGN KEY (task_type_id) REFERENCES task_type(id)
Referenced by:
    TABLE "news" CONSTRAINT "news_task_id_fkey" FOREIGN KEY (task_id) REFERENCES task(id)
    TABLE "notification" CONSTRAINT "notification_task_id_fkey" FOREIGN KEY (task_id) REFERENCES task(id)
    TABLE "preview_file" CONSTRAINT "preview_file_task_id_fkey" FOREIGN KEY (task_id) REFERENCES task(id)
    TABLE "production_schedule_version_task_link" CONSTRAINT "production_schedule_version_task_link_task_id_fkey" FOREIGN KEY (task_id) REFERENCES task(id)
    TABLE "subscription" CONSTRAINT "subscription_task_id_fkey" FOREIGN KEY (task_id) REFERENCES task(id)
    TABLE "task_person_link" CONSTRAINT "task_person_link_task_id_fkey" FOREIGN KEY (task_id) REFERENCES task(id)
    TABLE "time_spent" CONSTRAINT "time_spent_task_id_fkey" FOREIGN KEY (task_id) REFERENCES task(id)
    TABLE "working_file" CONSTRAINT "working_file_task_id_fkey" FOREIGN KEY (task_id) REFERENCES task(id)
`````