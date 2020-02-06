## Globals

Globals can be defined in the application.properties files. There can be multiple files (for different tenants) and the global names can be prefixed by a deployment name. (More on that in the multi tenancy / multi deployment section)

## Authentication

At this point we don't really have a standard solution for authentication, most of our clients seem to request very specific solutions.
What we do support right now is:

### No authentication
No authentication (any username and password will work). Enable by supplying a (empty) com.dexels.navao.authentication.api.cfg file inside the config folder

### Simple static
Very simple file-based username password 
Enable by supplying a navajo.users.simple.cfg file inside the config folder
The contents should look something like this:
(there is an example file in navajo.example (but renamedas .disabled)) 
```ini
user.exampleuser=1,secretpassword
user.otheruser=2,alsosecretpassword
...
```
So this will enable two users:
 - Userid 1, username: exampleuser password: secretpassword
 - Userid 2, username: otheruser password: alsosecretpassword

This is meant for development work, as it is not particularly secure (we have a plain text password), we could hash the password, that would add some security.

## OAuth 2 Server

**TODO** -> Also, create reference implementation

## Environment variables

**WiP**

* `CLUSTER`: e.g., demo.
* `DEBUG_SCRIPTS`: e.g., true.
* `DEVELOP_MODE`: e.g., false.
* `FILE_REPOSITORY_DEPLOYMENT`: e.g., develop.
* `FILE_REPOSITORY_FILEINSTALL`: e.g., config.
* `FILE_REPOSITORY_MONITORED`: e.g., config,resources,scripts.
* `FILE_REPOSITORY_PATH`: e.g., ./navajo.
* `FILE_REPOSITORY_TYPE`: e.g., multitenant.
* `HAZELCAST_SIMPLE`: e.g., true.
* `INSTANCENAME`: e.g., instance-1.
* `LOG_ALL_KAFKA`: e.g., true.
* `NAVAJO_REQUEST_TIMEOUT`: e.g., 7000.
* `NO_DBREPLICATION`: e.g., true.
* `NO_DBTRIGGER`: e.g., true.
* `REPLICATION_MESSAGE_FORMAT`: e.g., PROTOBUF.
* `TENANT_MASTER`: e.g., wildcard or Tenant1.
