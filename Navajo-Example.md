# Using the navajo example

We've built a small navajo example, along with a small demo database.
The demo database contains a few fake movies and actors.

Over time I intend to create a fully used navajo server.

At this point, it contains a few scripts:

- Some data scripts
- Some reactive scripts
- Some Entities

On the road map:

- Workflows
- Replication
- Tests for other endpoints (SFTP, Mail)

## Checking out the service

Clone the navajo example repository from GitHub:

```
git clone https://github.com/Dexels/navajo.example.git
```

## Starting the server

```
docker-compose up
```

The docker-compose command will look inside the docker-compose.yml file, and start all the containers that are mentioned there.
(Note you do need a pretty recent version of docker / docker-compose)

A docker compose file lists a few containers that it will start. The navajo container will be built based on the local folder and using the local Dockerfile file.

Once the log output has calmed down, you can use the Navajo server as any other one, listening on port 8181

The console is at http://localhost:8181/system/console
The tester is at http://localhost:8181/tester.html

(there is no authentication on the console and in the tester. In the tester you have to use a username / pw, it does not matter which)

It ships with two database, one postgres and one mongodb

The postgres database is at localhost:5432
(Connection string jdbc:postgresql://localhost:5432/dvdrental username: postgres, password: mysecretpassword)

The actual navajo project is in the navajo/ sub folder, which contains the usual scripts and configuration files. If you want to edit the code, go ahead, stop the docker-compose (^C the running terminal or type 'docker-compose down')

Then, to notify docker compose that the contents have changed type:

```
docker-compose build
```

to create a new version of the navajo container, then:

```
docker-compose up
```

to start the server again.

This is a little more cubersome than an instance that updates itself over github, but it is more practical for a demo. Also it creates the possibility to ship the entire container (or set of containers) which lowers the complexity of running a cluster.

Note that the container is based on the navajo/docker:latest base image. If there is a new version of this container, you'll need to do a:

```
docker pull navajo/docker:latest
```

before rebuilding using docker-compose build
