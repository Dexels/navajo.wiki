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

* `CLUSTER`: _e.g._, "demo".
* `CONSOLE_PASS`: _e.g._, "{sha-256}jGl25bVBBBW96Qi9Te4V37Fnqchz/Eu4qB9vKrRIqRg=".
* `CONSOLE_USER`: _e.g._, "admin".
* `DEBUG_SCRIPTS`: _e.g._, "true".
* `DEVELOP_MODE`: _e.g._, "false".
* `FILE_REPOSITORY_DEPLOYMENT`: _e.g._, "acceptance", "develop", "production", "test", or "training".
* `FILE_REPOSITORY_FILEINSTALL`: _e.g._, "config".
* `FILE_REPOSITORY_MONITORED`: _e.g._, "config,reactive,resources,scripts".
* `FILE_REPOSITORY_PATH`: _e.g._, "./navajo".
* `FILE_REPOSITORY_STORAGE`: _e.g._, "./tmp". 
* `FILE_REPOSITORY_TYPE`: _e.g._, "multitenant".
* `GIT_REPOSITORY_TEMP`: _e.g._, "/temp".
* `GIT_REPOSITORY_OUTPUT`: _e.g._, "/output".
* `GIT_REPOSITORY_STORAGE`: _e.g._, "/storage".
* `HAZELCAST_SIMPLE`: _e.g._, "true".
* `INSTANCENAME`: _e.g._, "instance-1".
* `INTERACTIVE`: _e.g._, "true".
* `LOG_ALL_KAFKA`: _e.g._, "true".
* `LOGAPPENDERS`: _e.g._, "out,stdout".
* `NAVAJO_REQUEST_TIMEOUT`: _e.g._, "7000".
* `NO_BUNDLESYNC`: _e.g._, "true".
* `NO_DBREPLICATION`: _e.g._, "true".
* `NO_DBTRIGGER`: _e.g._, "true".
* `NONINTERACTIVE`: _e.g._, "" or "-Dgosh.args=--nointeractive".
* `REPLICATION_MESSAGE_FORMAT`: _e.g._, "PROTOBUF".
* `TENANT_MASTER`: _e.g._, "wildcard" or "Tenant1".
