# Day 1 ( Oct 14 )

* I decided how the folder structure will be ( hexagonal )
* DB Design almost done
* I typed SQL codes for the DB diagram

# Day 2 ( Oct 15 )
* I decided how I will use PostgreSQL with Kubernetes
* I ran the PostgreSQL project with these objects Secrets, Deployment, Service ( LB ), PersistentVolume, and PersistentVolumeClaim in the cluster
* Also I wrote connection code for PostgreSQL in the auth service
* I created .env, .env.example, and config files.

# Day 3 ( Oct 15 )
* I added new folders cause I forgot these folders on the first day
* I wrote service code for connection to the RPC service
* I completed the dependency injection on the main.go file ( just server, DB, config )

# Day 4 ( Oct 16 )
* I wrote my auth service using grpc

# Day 5 ( Oct 17 )
* I wrote Register, Login, UpdateUser and Delete User
* I wrote a queries with Query Generator for PostgreSQL 

# Day 6 ( Oct 18 )
* I wrote yaml file for auth service
* I will use knative for services

# Day 7 ( Oct 19 )
* I updated the SQL file
* I think it is necessary to change the folder structure

# Day 8 ( Oct 20 )
* I tried to load test our auth service but the load test didn't work ( hey cli )
* Also today I lost a lot of time for resolve .env and config map problems
* I want to complete the auth service tomorrow also I will do a load test for the service

# Day 9 ( Oct 28 )
* I completed auth services without JWT
* I changed something in the db schema and SQL file
* Migration for PostgreSQL completed 
* I wrote yaml file for auth-service using Knative
* I tried a load test for auth-service with GRPCURL
* I changed the folder structure also I will update doc
* I created a docker hub repository for images ( https://hub.docker.com/repository/docker/bedirhangull/hrcubo-auth-service/general )

# Day 10 ( Oct 29 )
* I decided to develop cli tool for generating a hexagonal folder structure generator tool. Cause I will create a lot of microservice for the project, I need to create this folder structure. 
Project Link: https://github.com/bedirhangull/hexcraft
* tomorrow I will develop a log service

# Day 11 ( Oct 29 )
* Today I tried to publish hexcraft in homebrew but I didn't 
* But you can use with brew tap : https://github.com/bedirhangull/hexcraft 
* I will write readme file for this cli tool

# Day 12 (Oct 31)
* Successfully implemented HA (High Availability) setup for PostgreSQL
* Started MongoDB HA configuration but decided to transition to Helm for better management
* Key learnings: Stateful application deployment challenges in Kubernetes

# Day 13 (Nov 2)
* Attempted Helm implementation for log service
* Encountered challenges with MongoDB Helm charts - documented specific issues
* Successfully developed CRUD endpoints: create and delete logs
* Decision: Will proceed with Helm for PostgreSQL due to its simpler structure

# Day 14 (Nov 3)
* Continued service development:
  - Implemented create log functionality
  - Implemented delete log functionality

# Day 15 (Nov 4)
* Completed log service implementation:
  - Added list all logs endpoint
  - Added get log by ID endpoint
* Infrastructure improvements:
  - Created MongoDB Kubernetes manifests
  - Implemented log-service with Knative
* Performance testing:
  - Conducted load tests using hey CLI

# Day 16 (Nov 5)
* Implemented tests for log service
* Evaluated Bazel but decided against it for HRcubo, as the project will primarily use a single programming language. May reconsider if project expands to multiple languages.

# Day 17 (Nov 6)
* Implemented CI/CD workflows

# Day 18 (18 November)
* I want to remove the ports section from the service yaml file, because kservices should work without the ports section. 
* But when I tried to run it this way, I couldn't send requests to the services.
* I will try to solve on tomorrow

# Day 19 (19 November)
* For the transactions in the auth service, I now contact the log service and log the transactions.
> just for register
* I wrote an external service for PostgreSQL 

# Day 20 (20 November)
* For the transactions in the auth service, I now contact the log service for the remaining operations and log the transactions
> Login
> Delete
> Update
* I wrote endpoint URL controller. If we are in the local we send a request to localhost for prod we will request the URL of service

# Day 21 (21 November)
* I installed redis using helm
* Connection from auth service is done

# Day 22 (22 November)
* Get service URL func issue fixed
* Cache implementation for auth service done. For these services: 
> Register
> Login
> Update
> Delete

# Day 23 (23 November)
* I tried to monitor collection metrics using Prometheus and Grafana
> https://knative.dev/docs/serving/observability/metrics/collecting-metrics/

# Day 24 (25 November)
* I started a new dx open-source tool. ( proto file generator )

# Day 25 ( 02 December)
* I decided the name of proto file parser
* I created new repository: : https://github.com/bedirhangull/protolex







































