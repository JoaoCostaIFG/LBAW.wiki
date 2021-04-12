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

| Module identification                      | Description                                                                                                                                                                                                                                                                   |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| M01: Authentication and individual profile | Web resources associated with user authentication and own individual profile management. These include the following features: login/logout, registration, credential recovery, viewing and editing own personal information, and account deletion.                           |
| M02: Questions                             | Web resources associated with questions posted by users. These include the following features: question searching, question posting, and viewing questions.                                                                                                                   |
| M03: Answers and comments                  | Web resources associated with answers and comments. These include the following features: ratings of posts, answering questions, commenting on posts, and editing posted answers/comments.                                                                                    |
| M04: Other user's profiles                 | Web resources associated with viewing other user's profiles. These include the following features: viewing user's public personal information, contributions, achievements, and reputation.                                                                                   |
| M05: Administration and static pages       | Web resources associated with the administration of the web application and its users. These include the following features: adding/editing the news, about and contact informations on the page, accepting post edition proposals, handling user reports, and banning users. |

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
info:
  version: '1.0'
  title: SegmentationFault
  description: SegmentationFault OpenAPI specification
paths:
  /login:
    get:
      operationId: R101
      summary: 'R101: Login form'
      description: 'Provide login form. Access: PUB'
      tags:
        - 'M01: Authentication and individual profile'
      responses:
        '200':
          description: 'Ok.'
    post:
      operationId: R102
      summary: 'R102: Login action'
      description: 'Process the login form submission. Access: PUB'
      tags:
        - 'M01: Authentication and individual profile'
      requestBody:
        required: true
        content:
          application/x-www-form-urlenconded:
            schema:
              type: object
              properties:
                email:
                  type: string
                password:
                  type: string
              required:
                - email
                - password
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to user profile.'
                  value: '/users/{id}'
                302Error:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'
  /logout:
    post:
      operationId: R103
      summary: 'R103: Logout action'
      description: 'Logout the current authenticated used. Access: USR, ADM'
      tags:
        - 'M01: Authentication and individual profile'
      responses:
        '302':
          description: 'Redirect after processing the logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to home page.'
                  value: '/'
  /register:
    get:
      operationId: R104
      summary: 'R104: Register Form'
      description: 'Provide new user registration form. Access: PUB'
      tags:
        - 'M01: Authentication and individual profile'
      responses:
        '200':
          description: 'Ok.'
    post:
      operationId: R105
      summary: 'R105: Register Action'
      description: 'Processes the new user registration form submission. Access: PUB'
      tags:
        - 'M01: Authentication and individual profile'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                username:
                  type: string
                password:
                  type: string
                  format: password
                repeat_password:
                  type: string
                  format: password
              required:
                - email
                - username
                - password
                - repeat_password
      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful user creation. Redirect to user profile.'
                  value: '/users/{id}'
                302Failure:
                  description: 'Failed user creation. Redirect to register form.'
                  value: '/resgister'
  /user:
    get:
      operationId: R106
      summary: "R106: View own profile"
      description: "Show the information of the authenticated user's profile. Access: OWN"
      tags:
        - 'M01: Authentication and individual Profile'
      responses:
        '200':
          description: 'Ok.'
        '401':
          description: 'Unauthorized (not signed-in).'

  /api/questions:
    get:
      operationId: R201
      summary: 'R201: Search questions API'
      description: 'Searches for questions and returns the results as JSON. Access: PUB.'
      tags: 
        - 'M02: Questions'
      parameters:
        - in: query
          name: query
          description: String to use for full-text search
          schema:
            type: string
          required: false
        - in: query
          name: item
          description: Comma-separated topics of the question
          schema:
            type: string
          required: false
        - in: query
          name: owner
          description: Boolean with the owner flag value
          schema:
            type: boolean
          required: false
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    title:
                      type: string
                    content:
                      type: string
                    date:
                      type: string
                    owner:
                      type: string
                    topics:
                      type: string
                    bounty:
                      type: integer
                    score:
                      type: integer
                    answers:
                      type: string
                    comments:
                      type: string
                example:
                  - id: 1
                    title: 'Why is processing a sorted array faster than processing an unsorted array?'
                    content: 'Here is a piece of C++ code that shows some very peculiar behavior. For some strange reason, sorting the data miraculously makes the code almost six times faster'
                    date: '2012-06-27'
                    owner: GManNickG
                    topics: 'java, c++, performance, optimization, branch-prediction'
                    bounty: 500
                    score: 25407
                    answers: '2, 3, 4'
                    comments: '5, 6'
        '404':
          description: 'Not found.'
  /api/answers/${id}:
    get:
      operationId: R301
      summary: 'R301: View a question'
      description: 'Searches for a given question and returns the results as JSON. Access: PUB.'
      tags: 
        - 'M02: Questions'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    content:
                      type: string
                    date:
                      type: string
                    owner:
                      type: string
                    score:
                      type: integer
                    comments:
                      type: string
                example:
                  - id: 2
                    content: 'You are a victim of branch prediction fail.'
                    date: '2012-06-27'
                    owner: Mysticial
                    score: 32952
                    comments: '7, 8, 9, 10'
        '404':
          description: 'Not found.'
  /api/comments/${id}:
    get:
      operationId: R302
      summary: 'R302: View a question'
      description: 'Searches for a given comment and returns the results as JSON. Access: PUB.'
      tags: 
        - 'M02: Questions'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    content:
                      type: string
                    date:
                      type: string
                    owner:
                      type: string
                    score:
                      type: integer
                example:
                  - id: 7
                    content: 'this is all C++?'
                    date: '2012-07-01'
                    owner: 'Hanna Mcquaig'
                    score: 24
        '404':
          description: 'Not found.'

  /users/{id}:
    get:
      operationId: R401
      summary: "R401: View a user's profile"
      description: "Show the public information of a user's profile. Access: PUB"
      tags:
        - "M04: Other user's profiles"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok.'
        '404':
          description: 'Not found.'
 
servers:
  - description: Production server
    url: http://dbm.fe.up.pt
externalDocs:
  description: Find more info here
  url: https://git.fe.up.pt/lbaw/components/-/wikis/eap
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

