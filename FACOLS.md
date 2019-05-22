Our [README](https://github.com/department-of-veterans-affairs/caseflow#start-your-dev-environment) has basic FACOLS setup information. We also have documentation on [how to add new data to FACOLS](https://github.com/department-of-veterans-affairs/caseflow/blob/master/docs/FACOLS.md). This page goes into more details and specifies some debugging steps.

FACOLS is our fake version of VACOLS which we use for local development and testing. We built it to run our test and development code in an environment as close to production as possible.

As part of our DMS backup of VACOLS, we have the following [script](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/ansible/utility-roles/vacols-schema-update/files/get_vacols_schema_ddl.sql) which dumps the VACOLS schema. To build FACOLS we created our own Oracle image based on the information from [here](https://github.com/oracle/docker-images/tree/master/OracleDatabase/SingleInstance). We modified provided Dockerfile to include our own set of scripts and schema. Our Dockerfile is located [here](https://github.com/department-of-veterans-affairs/caseflow/blob/master/local/vacols/Dockerfile).

# Running the image

We have an automated script that you can run with `rake local:build` that runs commands to bring up your development and test environment. To destroy it all you can run `rake local:destroy`.

This starts up the container, and applies the schema files. When it says it's ready, you should be able to connect and use it.

You can also download the FACOLS image instead if building it. Follow these steps:

Note: in this example, the latest image is `facols:20190508`. To find the latest image name, check our [circleci config](https://github.com/department-of-veterans-affairs/caseflow/blob/master/.circleci/config.yml#L25)

0. Clean up if you had a previous FACOLS setup: `docker-compose down --remove-orphans`
1. Follow the instructions [here](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/README.md#getting-a-session-from-the-aws-cli) to get MFA 
2. `eval $(aws ecr get-login --no-include-email --region us-gov-west-1)`
3. `docker login`
4. `docker pull 008577686731.dkr.ecr.us-gov-west-1.amazonaws.com/facols:20190508`
5. `docker tag 008577686731.dkr.ecr.us-gov-west-1.amazonaws.com/facols:20190508 vacols_db:latest`
6. `docker-compose up -d`
7. Seed FACOLS: `bundle exec rake local:vacols:seed`

# Development data pipeline

In order to develop against real data we created a data pipeline to pull data from a prod copy, sanitize, save it into CSVs and import it into FACOLS. [This document](https://github.com/department-of-veterans-affairs/caseflow/blob/master/docs/FACOLS.md) explains how to add new data and new tables into our FACOLS records.

# Circle CI

We use Circle CI to run all of our tests before devs can merge their changes. To enable Oracle on Circle, we publish our built image to ECR. This can be done with the [following script](https://github.com/department-of-veterans-affairs/caseflow/blob/master/local/vacols/build_push.sh). Our [Circle CI configuration file](https://github.com/department-of-veterans-affairs/caseflow/blob/master/.circleci/config.yml) then specifies this container to pull in and run against. The Circle CI config file also runs `rake local:vacols:wait_for_connection` in the main container, which pings FACOLS until it gets a response. This indicates the container is ready to run tests.

# Crashes

Our Docker setup can be unstable on some machines. This can result in crashes. You might notice this when a request to the rails server hangs or a test hangs. For some people this happens regularly at 5pm EST/6pm EDT. You can try to restart the container: `docker-compose restart`. If that fails, restarting the docker service from the UI, and then running `docker-compose restart` when it comes back up should fix it.

# Debugging FACOLS

We've encountered a few types of problems with the FACOLS setup.

1) Something gets corrupted. This is the most common case. To solve this problem run `docker system prune`. This nukes your Docker setup so you can start over.

1) Not enough memory/cpu. Unfortunately running the docker container is really heavy. Many devs have found the need to increase the amount of resources available to Docker. You can do this in the preferences menu from the Docker UI. You should try this if running `docker system prune` and then setting up the container didn't work. Increasing disk space, memory, or CPUs might help. We recommend the following settings:
```
Disk image size: 96.0 GB
CPUs: 4
Memory: 4.0 GiB
Swap: 1.0 GiB
```