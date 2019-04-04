Our [README](https://github.com/department-of-veterans-affairs/caseflow#start-your-dev-environment) has basic FACOLS setup information. We also have documentation on [how to add new data to FACOLS](https://github.com/department-of-veterans-affairs/caseflow/blob/master/docs/FACOLS.md). This page goes into more details and specifies some debugging steps.

FACOLS is our fake version of VACOLS which we use for local development and testing. We built it to run our test and development code in an environment as close to production as possible.

As part of our DMS backup of VACOLS, we have the following [script](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/ansible/utility-roles/vacols-schema-update/files/get_vacols_schema_ddl.sql) which dumps the VACOLS schema. To build FACOLS we build a Docker image on top of the Oracle provided [DB image](https://hub.docker.com/_/oracle-database-enterprise-edition). Our [Dockerfile](https://github.com/department-of-veterans-affairs/caseflow/blob/master/local/vacols/Dockerfile) adds the sql files dumped by the above script. This is a snapshot of VACOLS's schema from 2017, but we don't expect many changes to it, and we haven't needed to update it yet. We also copy over a script we created called [`/home/oracle/setup/dockerInitWithSchema.sh`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/local/vacols/dockerInitWithSchema.sh). This script is mostly from the Oracle Docker image, with a few modifications so that at runtime we'll run our own scripts to setup the DB schema.

# Running the image

We have an automated script that you can run with `rake local:build` that runs commands to bring up your development and test environment. To destroy it all you can run `rake local:destroy`.

To just setup the VACOLS containers you can do the following.

```
rake local:vacols:setup
```

To bring up the test container run:

```
RAILS_ENV=test rake local:vacols:setup
```

This starts up the container, and applies the schema files. When it says it's ready, you should be able to connect and use it.

To seed data, run `rake local:vacols:seed`.

# Development data pipeline

In order to develop against real data we created a data pipeline to pull data from a prod copy, sanitize, save it into CSVs and import it into FACOLS. [This document](https://github.com/department-of-veterans-affairs/caseflow/blob/master/docs/FACOLS.md) explains how to add new data and new tables into our FACOLS records.

# Circle CI

We use Circle CI to run all of our tests before devs can merge their changes. To enable Oracle on Circle, we publish our built image to ECR. This can be done with the [following script](https://github.com/department-of-veterans-affairs/caseflow/blob/master/local/vacols/build_and_push.sh). Our [Circle CI configuration file](https://github.com/department-of-veterans-affairs/caseflow/blob/master/.circleci/config.yml) then specifies this container to pull in and run against. The `dockerInitWithSchema.sh` script specified in the `CMD` of the Dockerfile will run and setup the schema. The Circle CI config file also runs `rake local:vacols:wait_for_connection` in the main container, which pings FACOLS until it gets a response. This indicates the container is ready to run tests.

# Crashes

Our Docker setup can be unstable on some machines. This can result in crashes. You might notice this when a request to the rails server hangs or a test hangs. For some people this happens regularly at 5pm EST/6pm EDT. You can try to restart the container: `docker-compose restart`. If that fails, restarting the docker service from the UI, and then running `docker-compose restart` when it comes back up should fix it.

# Debugging FACOLS

We've encountered a few types of problems with the FACOLS setup.

1) Something gets corrupted. This is the most common case. To solve this problem run `docker system prune --volumes`. This nukes your Docker setup so you can start over. Beware, if you use Docker for other projects, this will remove those volumes as well. If you need to keep some around, you might need to be more precise in what volumes and images you remove. Docker keeps all persisted information in volumes. These volumes are defined in our docker-compose file. If your setup is corrupted and you don't remove the volumes using `docker system prune --volumes` or individually with `docker volume rm <volume_name>` then restarting the container will not help as the volume will be the same.
1) Running rake local:vacols:setup logs out: 
    ```
    [36mVACOLS_DB-development     |[0m tail: cannot open '/u01/app/oracle/diag/rdbms/bvap/BVAP/trace/alert_BVAP.log' for reading: No such file or directory
    [36mVACOLS_DB-development     |[0m tail: no files remaining
    [36mVACOLS_DB-development exited with code 1
    ```
    Try running docker-compose down --rmi all -v --remove-orphans and then running the setup again.
1) `OCIError: ORA-24454: client host name is not set`. The fix is to edit your `/etc/hosts` file and alias `127.0.0.1` to the hostname of your computer. You'll need to keep updating this if your hostname changes. Then restart your docker containers via `docker-compose restart`, otherwise the hostname mappings aren't picked up and you'll hit this error: `OCIError: ORA-12514: TNS:listener does not currently know of service requested in connect descriptor`
1) Not enough memory/cpu. Unfortunately running the docker container is really heavy. Many devs have found the need to increase the amount of resources available to Docker. You can do this in the preferences menu from the Docker UI. You should try this if running `docker system prune --volumes` and then setting up the container didn't work. Increasing disk space, memory, or CPUs might help. Consult other members of the team for what combinations work for them.

Setting docker preferences: [[images/DockerPreferences.png]]

Setting docker resources: [[images/DockerResources.png]]

Setting docker disk space: [[images/DockerDiskSpace.png]]