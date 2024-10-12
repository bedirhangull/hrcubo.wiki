## Folder structure of codebase

This codebase follows a structured approach, where the key directories are cmd, pkg, and internal. This structure helps to maintain clean code organization and separates concerns efficiently. While the folder structure may vary slightly across different services, the following structure is common:

```
├── cmd
├── pkg
└── internal
    ├── core
    │   ├── domain
    │   │   ├──
    │   │   └── 
    │   ├── ports
    │   │   ├── 
    │   │   └── 
    │   └── xservices
    │       └── x
    │           └── 
    ├── handlers
    └── repositories
```



* The cmd directory contains the entry points for the application. This is where the main.go files are usually located.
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


**users table**

| value           | type      | is_primary | is_unique | index | none |
|-----------------|-----------|------------|-----------|-------|------|
| id              | uuid      | +          | +         | +     | -    |
| email           | varchar   | -          | +         | +     | -    |
| phone           | varchar   | -          | +         | +     | -    |
| first_name      | varchar   | -          | -         | -     | -    |
| last_name       | varchar   | -          | -         | -     | -    |
| role            | smallint? | -          | -         | -     | -    |
| image_id        | uuid      | -          | -         | -     | -    |
| is_user_premium | bool      | -          | -         | -     | -    |
| created_at      | timestamp | -          | -         | -     | -    |
| updated_at      | timestamp | -          | -         | -     | -    |
| last_login_at   | timestamp | -          | -         | -     | -    |

** applies table




