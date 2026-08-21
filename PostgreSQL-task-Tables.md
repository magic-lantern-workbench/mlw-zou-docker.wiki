This page identifies the tables used for Kistsu tasks.

# task Table

This table defines a task.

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

# task_status Table

This table defines the status of a task.

`````
                            Table "public.task_status"
       Column        |            Type             | Collation | Nullable | Default 
---------------------+-----------------------------+-----------+----------+---------
 name                | character varying(40)       |           | not null | 
 archived            | boolean                     |           |          | 
 short_name          | character varying(10)       |           | not null | 
 description         | text                        |           |          | 
 color               | character varying(7)        |           | not null | 
 priority            | integer                     |           |          | 
 is_done             | boolean                     |           |          | 
 is_artist_allowed   | boolean                     |           |          | 
 is_client_allowed   | boolean                     |           |          | 
 is_retake           | boolean                     |           |          | 
 is_feedback_request | boolean                     |           |          | 
 is_default          | boolean                     |           |          | 
 is_wip              | boolean                     |           |          | 
 shotgun_id          | integer                     |           |          | 
 for_concept         | boolean                     |           |          | false
 id                  | uuid                        |           | not null | 
 created_at          | timestamp without time zone |           |          | 
 updated_at          | timestamp without time zone |           |          | 
Indexes:
    "task_status_pkey" PRIMARY KEY, btree (id)
    "ix_task_status_is_default" btree (is_default)
    "ix_task_status_is_done" btree (is_done)
    "ix_task_status_is_feedback_request" btree (is_feedback_request)
    "ix_task_status_is_wip" btree (is_wip)
    "ix_task_status_short_name" UNIQUE, btree (short_name)
Referenced by:
    TABLE "comment" CONSTRAINT "comment_task_status_id_fkey" FOREIGN KEY (task_status_id) REFERENCES task_status(id)
    TABLE "project_task_status_link" CONSTRAINT "project_task_status_link_task_status_id_fkey" FOREIGN KEY (task_status_id) REFERENCES task_status(id)
    TABLE "project_template_task_status_link" CONSTRAINT "project_template_task_status_link_task_status_id_fkey" FOREIGN KEY (task_status_id) REFERENCES task_status(id)
    TABLE "status_automation" CONSTRAINT "status_automation_in_task_status_id_fkey" FOREIGN KEY (in_task_status_id) REFERENCES task_status(id)
    TABLE "status_automation" CONSTRAINT "status_automation_out_task_status_id_fkey" FOREIGN KEY (out_task_status_id) REFERENCES task_status(id)
    TABLE "task" CONSTRAINT "task_task_status_id_fkey" FOREIGN KEY (task_status_id) REFERENCES task_status(id)
`````
