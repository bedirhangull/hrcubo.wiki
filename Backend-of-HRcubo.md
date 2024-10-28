## Folder structure of services

This codebase follows a structured approach, where the key directories are cmd, pkg, and internal. This structure helps to maintain clean code organization and separates concerns efficiently. While the folder structure may vary slightly across different services, the following structure is common:

```
├── cmd
│   └── main.go
├── pkg
│   ├── logger
│   │   └── logger.go
│   └── util
│       └── util.go
├── internal
│   ├── adapter
│   │   ├── config
│   │   │   └── config.go
│   │   ├── grpcserver
│   │   │   ├── handler.go
│   │   │   └── server.go
│   │   ├── proto
│   │   │   ├── [generated].pb.go
│   │   │   ├── [proto-file-name].proto
│   │   │   └── [generated].go
│   │   └── storage
│   │       ├── [db-name]
│   │       │   ├── db.go
│   │       │   ├── migrations
│   │       │   │   ├── [version]_[migration_name]_[down | up].[type]
│   │       │   └── repository
│   │       │       └── 
│   │       └── redis
│   └── core
│       ├── domain
│       ├── port
│       │   └── 
│       └── service
│           └── [service].go
└── test
```

## Key Directory Explanations

* **cmd/:** Contains the entry points for the application. This is where the main.go files are located.
* The pkg directory holds external packages that are meant to be reusable by other projects. Anything in this folder is public and can be shared across different projects.
* The internal directory houses the core business logic of the application. Everything within internal is private to this project and cannot be imported by other projects, ensuring encapsulation.
* Domain folder defines the domain models and entities of the application. It contains the core structures, types, and business rules that make up the domain.
* The ports define interfaces and contracts that drive the interaction between external systems and the internal services. 
* This contains the application services that implement the business logic. 
* The handlers folder is responsible for handling incoming requests or events. This could include HTTP request handlers, gRPC servers, or event-driven consumers.
* Repositories folder contains the data access logic, such as repositories that interact with the database.

![folder structure](https://i.imghippo.com/files/97oL11728726246.png)

***

## DB Diagram

link of db diagram: https://drawsql.app/teams/hrcubo/diagrams/hrcubo

![db_diagram_of_hrcubo](https://i.imghippo.com/files/pQyvm1729171694.png)


**users table**

| value           | type      | is_primary | is_unique | index | none |
|-----------------|-----------|------------|-----------|-------|------|
| id              | uuid      | +          | +         | +     | -    |
| email           | varchar   | -          | +         | +     | -    |
| password        | varchar   | -          | +         | -     | -    |
| phone           | varchar   | -          | +         | +     | -    |
| first_name      | varchar   | -          | -         | -     | -    |
| last_name       | varchar   | -          | -         | -     | -    |
| role            | smallint? | -          | -         | -     | -    |
| image_id        | uuid      | -          | -         | -     | -    |
| is_user_premium | bool      | -          | -         | -     | -    |
| created_at      | timestamp | -          | -         | -     | -    |
| updated_at      | timestamp | -          | -         | -     | -    |
| last_login_at   | timestamp | -          | -         | -     | -    |

***

**applicants table**

| value      	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|------------	|-----------	|------------	|-----------	|-------	|------	|
| id         	| uuid      	| +          	| +         	| +     	| -    	|
| first_name 	| varchar   	| -          	| -         	| +     	| -    	|
| last_name  	| varchar   	| -          	| -         	| +     	| i    	|
| stage      	| smallint  	| -          	| -         	| -     	| -    	|
| email      	| varchar   	| -          	| -         	| -     	| -    	|
| phone      	| varchar   	| -          	| -         	| -     	| -    	|
| resume_id  	| uuid      	| -          	| -         	| +     	| -    	|
| rate       	| smallint  	| -          	| -         	| -     	| +    	|
| created_at 	| timestamp 	| -          	| -         	| -     	| -    	|
| joined_at  	| timestamp 	| -          	| -         	| -     	| -    	|

***

**saved applicants table**

| value      | type      | is_primary | is_unique | index | none |
|------------|-----------|------------|-----------|-------|------|
| id         | uuid      | +          | +         | +     | -    |
| user_id    | uuid      | -          | -         | +     | -    |
| applier_id | uuid      | -          |           |       |      |
| created_at | timestamp | -          | -         | -     | -    |
| updated_at | timestamp | -          | -         | -     | -    |


***


**invites table**

| value      	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|------------	|-----------	|------------	|-----------	|-------	|------	|
| id         	| uuid      	| +          	| +         	| +     	| -    	|
| from_id    	| uuid      	| -          	| -         	| +     	| -    	|
| to_id      	| uuid      	| -          	| -         	| +     	| -    	|
| team_id    	| uuid      	| -          	| -         	| -     	| -    	|
| status     	| varchar   	| -          	| -         	| -     	| -    	|
| team_name  	| varchar   	| -          	| -         	| -     	| -    	|
| created_at 	| timestamp 	| -          	| -         	| -     	| -    	|
| updated_at 	| timestamp 	| -          	| -         	| -     	| -    	|

***

**assets table**

| value      	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|------------	|-----------	|------------	|-----------	|-------	|------	|
| id         	| uuid      	| +          	| +         	| +     	| -    	|
| user_id    	| uuid      	| -          	| -         	| +     	| -    	|
| file_name  	| varchar   	| -          	| -         	| -     	| -    	|
| file_type  	| varchar   	| -          	| -         	| -     	| -    	|
| file_path  	| text      	| -          	| +         	| -     	| -    	|
| created_at 	| timestamp 	| -          	| -         	| -     	| -    	|
| updated_at 	| timestamp 	| -          	| -         	| -     	| -    	|

***

**teams table**

| value          	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|----------------	|-----------	|------------	|-----------	|-------	|------	|
| id             	| uuid      	| +          	| +         	| +     	| -    	|
| team_name      	| varchar   	| -          	| -         	| +     	| -    	|
| team_image_url 	| uuid      	| -          	| -         	| -     	| -    	|
| created_at     	| timestamp 	| -          	| -         	| -     	| -    	|
| updated_at     	| timestamp 	| -          	| -         	| -     	| -    	|

**user teams table**

| value     	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|-----------	|-----------	|------------	|-----------	|-------	|------	|
| id        	| uuid      	| +          	| +         	| +     	| -    	|
| team_id   	| uuid      	| -          	| +         	| -     	| -    	|
| joined_at 	| timestamp 	| -          	| -         	| -     	| -    	|

***

**applications table**

| value      	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|------------	|-----------	|------------	|-----------	|-------	|------	|
| id         	| uuid      	| +          	| +         	| +     	| -    	|
| job_id     	| uuid      	| -          	| -         	| -     	| -    	|
| applied_at 	| timestamp 	| -          	| -         	| -     	| -    	|
| updated_at 	| timestamp 	| -          	| -         	| -     	| -    	|

***

**jobs table**

| value        	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|--------------	|-----------	|------------	|-----------	|-------	|------	|
| id           	| uuid      	| +          	| +         	| +     	| -    	|
| team_id      	| uuid      	| -          	| -         	| +     	| -    	|
| description  	| uuid      	| -          	| -         	| -     	| -    	|
| created_from 	| uuid      	| -          	| -         	| -     	| -    	|
| created_at   	| timestamp 	| -          	| -         	| -     	| -    	|
| updated_at   	| timestamp 	| -          	| -         	| -     	| -    	|

***

**notifications table in the mongo**

| value                	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|----------------------	|-----------	|------------	|-----------	|-------	|------	|
| id                   	| uuid      	| +          	| +         	| +     	| -    	|
| from_id              	| uuid      	| -          	| -         	| -     	| -    	|
| to_id                	| uuid      	| -          	| -         	| -     	| -    	|
| notification_title   	| varchar   	| -          	| -         	| -     	| -    	|
| notification_content 	| varchar   	| -          	| -         	| -     	| -    	|
| created_at           	| timestamp 	| -          	| -         	| -     	| -    	|
| updated_at           	| timestamp 	| -          	| -         	| -     	| -    	|

***

**logs table in the mongo**

| value             	| type      	| is_primary 	| is_unique 	| index 	| none 	|
|-------------------	|-----------	|------------	|-----------	|-------	|------	|
| id                	| uuid      	| +          	| +         	| +     	| -    	|
| from_id           	| uuid      	| -          	| -         	| -     	| -    	|
| event             	| varchar   	| -          	| -         	| -     	| -    	|
| event_description 	| varchar   	| -          	| -         	| -     	| -    	|
| created_at        	| timestamp 	| -          	| -         	| -     	| -    	|
| updated_at        	| timestamp 	| -          	| -         	| -     	| -    	|


