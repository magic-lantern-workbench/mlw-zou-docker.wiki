This page provides documentation for troubleshooting the Kitsu API, Zou. The information on this page targets the configuration used in the **mlw-zou-docker** Docker Compose project.

# Error logs

Main error logs are stored in the _/opt/zou/gunicorn_error.log_ file.

# Status route

To know if all the required services are up, you can connect to the following route: http://localhost:5000/status.

You should see something like this:

`````
{
    "name":"Zou",
    "version":"1.0.64",
    "database-up":true,
    "key-value-store-up":true,
    "event-stream-up":true,
    "job-queue-up":false,
    "indexer-up":false
}
`````

If one of the service is set to false, it means that it is down or that Zou cannot connect to it. Zou cannot run properly in that case.

Database refers to Posgres, Key Value Store refers to Redis, Event Stream refers to zou-events service, job queue refers to zou-jobs service.

# PostgreSQL Commands

## Extract Schema to a File

Run this command from your host terminal to export the schema structure without any table data:

`````
docker exec -i <container_name> pg_dump -U <username> -d <database_name> --schema-only > schema.sql
`````

For example:

`````
docker exec -i zou-postgres pg_dump -U zou -d zoudb --schema-only > schema.sql
`````

## View the Schema Interactively

If you just want to inspect the tables and columns inside your terminal instead of saving them to a file, open the interactive PostgreSQL terminal:

`````
docker exec -it <container_name> psql -U <username> -d <database_name>
`````

For example:

`````
docker exec -it zou-postgres psql -U zou -d zoudb
`````

Once inside the psql prompt (i.e. '**zoudb=#**'), use these internal shortcuts:

* **\dn** : List all schemas.
* **\dt** : List all tables in the current schema.
* **\d <table_name>** : View columns, data types, and constraints for a specific table.
* **\h** : Help
* **\q** : Exit the prompt.

# References

* [CGWire Troubleshooting](https://zou.cg-wire.com/troubleshooting/)