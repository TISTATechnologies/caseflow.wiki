FACOLS is our fake version of VACOLS which we use for local development and testing. We built it so that we could run our code in CI and while development in an environment as close to production as possible.

As part of our DMS backup of VACOLS, we have the following [script](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/ansible/utility-roles/vacols-schema-update/files/get_vacols_schema_ddl.sql) which dumps the schema to a few files. To build FACOLS we built a Docker image on top of the Oracle provided [DB image](https://hub.docker.com/_/oracle-database-enterprise-edition). Our [Dockerfile](https://github.com/department-of-veterans-affairs/caseflow/blob/master/local/vacols/Dockerfile) adds the sql files dumped by the above script. We also copy over a script we created called [`/home/oracle/setup/dockerInitWithSchema.sh`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/local/vacols/dockerInitWithSchema.sh). This script is mostly from the Oracle Docker image, with a few modifications so that at runtime we'll run our own scripts to setup the DB schema.

# Running the image

# Development data pipeline

# Circle CI

We have a pipeline that  

# Debugging FACOLS

We've encountered a few types of problems with the FACOLS setup.

1) Something gets corrupted. This is the most common case. To solve this problem run `docker system prune --volumes`. This pretty much nukes your Docker setup so you can start over. Beware, if you use Docker for other projects, this will remove those volumes as well. If you need to keep some around, you might need to be more precise in what volumes and images you remove.
2) Not enough memory/cpu. Unfortunately the docker container is really heavy, so many devs have found the need to increase the amount of resources available to Docker. You can do this in the 