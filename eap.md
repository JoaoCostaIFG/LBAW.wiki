# EAP: Architecture Specification and Prototype

## A7: High-level architecture. Privileges. Web resources specification

This document deals with the catalog of resources and their properties,
including: references to the graphical interfaces (GUI), and the format of JSON
responses.

This specification adheres to the **OpenAPI** standard using **YAML**.

### 1. Overview

These modules provide an overview of the web application to implement. The web
resources associated with these are detailed in their individual documentation
later in the document.

| Module identification                      | Description                                                                                                                                                                                                                                                                       |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| M01: Authentication and individual profile | Web resources associated with user authentication and own individual profile management. These include the following features: login/logout, registration, credential recovery, edition of personal information, account deletion, achievements, and reputation.                  |
| M02: Questions                             | Web resources associated with questions posted by users. These include the following features: question searching, question posting, and viewing questions.                                                                                                                       |
| M03: Answers and comments                  | Web resources associated with answers and comments. These include the following features: ratings of posts, answering questions, commenting on posts, and editing posted answers/comments.                                                                                        |
| M04: Other user's profiles                 | Web resources associated with viewing other user's profiles. These include the following features: viewing user's public personal information, contributions, achievements, and reputation.                                                                                       |
| M05: Administration and static pages       | Web resources associated with the administration of the web application and its users. These include the following features: adding/editing the news, about and contact informations on the page, accepting question edition proposals, handling user reports, and banning users. |

### 2. Permissions

This section define the permissions used by each module to access its data and
features.

| Identification | Full name     | Description                                                      |
| -------------- | ------------- | ---------------------------------------------------------------- |
| PUB            | Public        | Users without privileges (not authenticated).                    |
| USR            | User          | Authenticated users                                              |
| OWN            | Owner         | Users that own the information, e.g.: own profile and questions. |
| ADM            | Administrator | Administrators and moderators of the web application.            |

### 3. OpenAPI Specification

OpenAPI specification in YAML format to describe the web application's web
resources.

Link to the `.yaml` file in the group's repository.

Link to the Swagger generated documentation (e.g.
`https://app.swaggerhub.com/apis-docs/...`).

```yaml
openapi: 3.0.0
```

---

## A8: Vertical prototype

> Brief presentation of the artefact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US01                 | Name of the user story | Priority of the user story | Description of the user story |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.

> Module M01: Module Name

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name

...

### 2. Prototype

> URL of the prototype plus user credentials necessary to test all features.  
> Link to the prototype source code in the group's git repository.

---

## Revision history

Changes made to the first submission:

1. Item 1
1. ..

---

GROUP21gg, DD/MM/2021

- Group member 1 name, email (Editor)
- Group member 2 name, email
- ...

