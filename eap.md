# EAP: Architecture Specification and Prototype

Assembling a community-driven database of knowledge by asking and answering
questions.

## A7: High-level architecture. Privileges. Web resources specification

This document deals with the catalog of resources and their properties,
including: references to the graphical interfaces (GUI), and the format of JSON
responses.

This specification adheres to the **OpenAPI** standard using **YAML**.

### 1. Overview

These modules provide an overview of the web application to implement. The web
resources associated with these are detailed in their individual documentation
later in the document.

| Module identification                      | Description                                                                                                                                                                                                                                                                         |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| M01: Authentication and individual profile | Web resources associated with user authentication and own individual profile management. These include the following features: login/logout, registration, credential recovery, viewing and editing own personal information, and account deletion.                                 |
| M02: Posts                                 | Web resources associated with questions, answers, and comments posted by users. These include the following features: question searching, question posting, and viewing questions, ratings of posts, answering questions, commenting on posts, and editing posted answers/comments. |
| M03: Other user's profiles                 | Web resources associated with viewing other user's profiles. These include the following features: viewing user's public personal information, contributions, achievements, and reputation.                                                                                         |
| M04: Administration and static pages       | Web resources associated with the administration of the web application and its users. These include the following features: adding/editing the news, about and contact informations on the page, accepting post edition proposals, handling user reports, and banning users.       |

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

[Link to the OpenAPI `.yaml` file](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/a7_openapi.yaml).

[Swagger generated documentation](https://app.swaggerhub.com/apis-docs/LBAW2113/SegmentationFault/1.0).

```yaml
openapi: 3.0.0
info:
  version: "1.0"
  title: SegmentationFault
  description: SegmentationFault OpenAPI specification
servers:
  - description: Production server
    url: http://dbm.fe.up.pt
externalDocs:
  description: Find more info here
  url: https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/wikis/eap
tags:
  - name: "M01: Authentication and individual profile"
  - name: "M02: Posts"
  - name: "M03: Other user's profiles"
  - name: "M04: Administration and static pages"
paths:
  /login:
    get:
      operationId: R101
      summary: "R101: Login form"
      description: "Provide login form. Access: PUB"
      tags:
        - "M01: Authentication and individual profile"
      responses:
        "200":
          description: "Ok."
    post:
      operationId: R102
      summary: "R102: Login action"
      description: "Process the login form submission. Access: PUB"
      tags:
        - "M01: Authentication and individual profile"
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
        "302":
          description: "Redirect after processing the login credentials."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description:
                    "Successful authentication. Redirect to user profile."
                  value: "/users/{id}"
                302Error:
                  description: "Failed authentication. Redirect to login form."
                  value: "/login"
  /logout:
    post:
      operationId: R103
      summary: "R103: Logout action"
      description: "Logout the current authenticated used. Access: USR"
      tags:
        - "M01: Authentication and individual profile"
      responses:
        "302":
          description: "Redirect after processing the logout."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful logout. Redirect to home page."
                  value: "/"
  /register:
    get:
      operationId: R104
      summary: "R104: Register form"
      description: "Provide new user registration form. Access: PUB"
      tags:
        - "M01: Authentication and individual profile"
      responses:
        "200":
          description: "Ok."
    post:
      operationId: R105
      summary: "R105: Register action"
      description:
        "Processes the new user registration form submission. Access: PUB"
      tags:
        - "M01: Authentication and individual profile"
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
        "302":
          description: "Redirect after processing the new user information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description:
                    "Successful user creation. Redirect to user profile."
                  value: "/users/{id}"
                302Failure:
                  description:
                    "Failed user creation. Redirect to register form."
                  value: "/register"
  /api/user:
    get:
      operationId: R106
      summary: "R106: View own profile API"
      description:
        "Returns the information of the authenticated user's profile as JSON.
        Access: OWN"
      tags:
        - "M01: Authentication and individual profile"
      responses:
        "200":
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
                    name:
                      type: string
                    username:
                      type: string
                    email:
                      type: string
                    about:
                      type: string
                    reputation:
                      type: integer
                example:
                  - id: 1
                    name: "Nachos"
                    username: "NachosNomNom"
                    email: "nachos@outlook.com"
                    about: "I'm hungry."
                    reputation: 999999
        "401":
          description: "Unauthorized (not signed-in)."
  /user:
    delete:
      operationId: R107
      summary: "R107: User deletion action"
      description: "Deletes a user. Access: OWN"
      tags:
        - "M01: Authentication and individual profile"
      responses:
        "302":
          description:
            "Redirect after processing the user deletion information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description:
                    "Successful user deletion. Redirect to register page."
                  value: "/register"
                302Failure:
                  description:
                    "Failed user deletion. Redirect to user profile page."
                  value: "/user"
    patch:
      operationId: R108
      summary: "R108: Edit user's profile"
      description: "Processes the new user profile information. Access: OWN"
      tags:
        - "M01: Authentication and individual profile"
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
      responses:
        "302":
          description:
            "Redirect after processing the updated user profile information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description:
                    "Successful profile editing. Redirect to user profile."
                  value: "/user"
                302Failure:
                  description:
                    "Failed profile editing. Redirect to profile editing page."
                  value: "/user"

  /api/questions:
    get:
      operationId: R201
      summary: "R201: Search questions API"
      description:
        "Searches for questions and returns the results as JSON. Access: PUB"
      tags:
        - "M02: Posts"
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
        "200":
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
                    author:
                      type: integer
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
                    title:
                      "Why is processing a sorted array faster than processing
                      an unsorted array?"
                    content:
                      "Here is a piece of C++ code that shows some very peculiar
                      behavior. For some strange reason, sorting the data
                      miraculously makes the code almost six times faster"
                    date: "2012-06-27"
                    author: 5
                    topics:
                      "java, c++, performance, optimization, branch-prediction"
                    bounty: 500
                    score: 25407
                    answers: "2, 3, 4"
                    comments: "5, 6"
        "404":
          description: "Not found."
  /user/ask:
    get:
      operationId: R202
      summary: "R202: Question submission form"
      description: "Provide new question submission form. Access: USR"
      tags:
        - "M02: Posts"
      responses:
        "200":
          description: "Ok."
    post:
      operationId: R203
      summary: "R203: Question submission action"
      description:
        "Processes the new user registration form submission. Access: USR"
      tags:
        - "M02: Posts"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                body:
                  type: string
                bounty:
                  type: integer
                tags:
                  type: string
              required:
                - title
                - body
      responses:
        "302":
          description: "Redirect after processing the new question information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description:
                    "Successful question posting. Redirect to new question."
                  value: "/question/${id}"
                302Failure:
                  description:
                    "Failed question posting. Redirect to new question posting
                    form."
                  value: "/user/ask"
  /question/${id}/answer:
    get:
      operationId: R204
      summary: "R204: Answer submission form"
      description: "Posts an answer to a question. Access: USR"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok."
    put:
      operationId: R205
      summary: "R205: Answer submission action"
      description:
        "Processes the new question answer form submission. Access: USR"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                body:
                  type: string
              required:
                - body
      responses:
        "302":
          description: "Redirect after processing the new answer information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description:
                    "Successful question answer posting. Redirect to question."
                  value: "/question/${id}"
                302Failure:
                  description:
                    "Failed question answer posting. Redirect to question answer
                    posting form."
                  value: "/question/${id}/answer"
  /question/${id}/close:
    post:
      operationId: R206
      summary: "R206: Close question"
      description: "Close the given question. Access: OWN, ADM"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "302":
          description: "Redirect after closing the question."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful close. Redirect to question page."
                  value: "/post/${id}"
  /post/${id}/vote:
    get:
      operationId: R207
      summary: "R207: Get a post's score"
      description: "Get the score of a post. Access: PUB"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok."
    put:
      operationId: R208
      summary: "R208: Vote on post"
      description: "Votes on a post. Access: USR"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                value:
                  type: integer
                  minimum: -1
                  maximum: 1
              required:
                - value
      responses:
        "200":
          description: "Ok."
        "500":
          description: "Internal server error."
    delete:
      operationId: R209
      summary: "R209: Vote deletion action"
      description: "Deletes a vote on a post. Access: OWN"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok."
        "500":
          description: "Internal server error."
  /post/${id}/edit:
    get:
      operationId: R210
      summary: "R210: Post edit form"
      description: "Provide post editing form. Access: OWN"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok."
    patch:
      operationId: R211
      summary: "R211: Post edit action"
      description: "Process the post editing form. Access: OWN"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                body:
                  type: string
                tags:
                  type: string
      responses:
        "302":
          description: "Redirect after processing the post editing information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description:
                    "Successful post editing. Redirect to post's page."
                  value: "/post/${id}"
                302Error:
                  description:
                    "Failed authentication. Redirect to post editing form."
                  value: "/post/${id}/edit"
  /api/answers/${id}:
    get:
      operationId: R212
      summary: "R212: View a question API"
      description:
        "Searches for a given answer and returns the results as JSON. Access:
        PUB"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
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
                    author:
                      type: integer
                    score:
                      type: integer
                    comments:
                      type: string
                example:
                  - id: 2
                    content: "You are a victim of branch prediction fail."
                    date: "2012-06-27"
                    owner: 6
                    score: 32952
                    comments: "7, 8, 9, 10"
        "404":
          description: "Not found."
  /api/comments/${id}:
    get:
      operationId: R213
      summary: "R213: View a comment API"
      description:
        "Searches for a given comment and returns the results as JSON. Access:
        PUB"
      tags:
        - "M02: Posts"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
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
                    author:
                      type: integer
                    score:
                      type: integer
                example:
                  - id: 7
                    content: "this is all C++?"
                    date: "2012-07-01"
                    author: 7
                    score: 24
        "404":
          description: "Not found."

  /users/{id}:
    get:
      operationId: R301
      summary: "R301: View a user's profile"
      description:
        "Show the public information of a user's profile. Access: PUB"
      tags:
        - "M03: Other user's profiles"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok."
        "404":
          description: "Not found."
  /users/{id}/ban:
    post:
      operationId: R302
      summary: "R302: Ban a user"
      description: "Ban a user from the website. Access: ADM"
      tags:
        - "M03: Other user's profiles"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "302":
          description: "Redirect after processing the ban."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description:
                    "Successful user ban. Redirect to administration page."
                  value: "/administration"
                302Failure:
                  description:
                    "Failed user ban. Redirect to administration page."
                  value: "/administration"
  /api/users/${id}:
    get:
      operationId: R303
      summary: "R303: View a user API"
      description:
        "Searches for a given user and returns the results as JSON. Access: PUB"
      tags:
        - "M03: Other user's profiles"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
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
                    name:
                      type: string
                    username:
                      type: string
                    email:
                      type: string
                    about:
                      type: string
                    reputation:
                      type: integer
                example:
                  - id: 1
                    name: "Nachos"
                    username: "NachosNomNom"
                    email: "nachos@outlook.com"
                    about: "I'm hungry."
                    reputation: 999999
        "404":
          description: "Not found."

  /administration:
    get:
      operationId: R401
      summary: "R401: View administration page"
      description:
        "Retrieve pending topic proposal and user reports forms. Access: ADM"
      tags:
        - "M04: Administration and static pages"
      responses:
        "200":
          description: "Ok."
        "401":
          description: "Unauthorized (not signed-in or admin)."
  /api/news:
    get:
      operationId: R402
      summary: "R402: Retreive news API"
      description: "Show the website's news. Access: PUB."
      tags:
        - "M04: Administration and static pages"
      responses:
        "200":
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
                    subtitle:
                      type: string
                    body:
                      type: string
                    date:
                      type: string
                    author:
                      type: integer
                example:
                  - id: 1
                    title: "Welcome to Segmentation Fault"
                    subtitle:
                      "Building a community-driven database of knowledge by
                      asking and answering questions."
                    body:
                      "We are proud to present the Segmentation float website. A
                      site where you can easily find any answer to any question.
                      Help us grow by submiting or asking a question."
                    date: "2012-06-27"
                    author: 2
        "404":
          description: "Not found."
    post:
      operationId: R403
      summary: "R403: Submit a news section API"
      description: "Insert a news section into the website. Access: ADM"
      tags:
        - "M04: Administration and static pages"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                id:
                  type: integer
                title:
                  type: string
                subtitle:
                  type: string
                body:
                  type: string
                date:
                  type: string
                author:
                  type: integer
              required:
                - id
                - title
                - author
      responses:
        "200":
          description: "News added successfully"
        "400":
          description: "Failed to add news"
```

---

## A8: Vertical prototype

The aim of this artefact is to validate the architecture presented, also serving
to gain familiarity with the technologies used in the project.

### 1. Implemented Features

#### 1.1. Implemented User Stories

#### User

| User Story reference | Name             | Priority   | Description                                                                               |
| -------------------- | ---------------- | ---------- | ----------------------------------------------------------------------------------------- |
| US01                 | View questions   | **high**   | As a user, I want to be able to see all questions                                         |
| US02                 | View profile     | **high**   | As a user, I want to be able to see members' profiles                                     |
| US03                 | Search           | **high**   | As a user, I want to be able to search for questions, users, and topics                   |
| US04                 | Filter question  | **high**   | As a user, I want to be able to filter questions so that I can find one that interests me |
| ~~US05~~             | View topics      | **medium** | As a user, I want to be able to see all topics                                            |
| US06                 | Filter topics    | **medium** | As a user, I want to be able to filter topics so that I can find one that interests me    |
| US07                 | View leaderboard | **medium** | As a user, I want to be able to see the site's reputation leaderboard                     |

#### Guest

| User Story reference | Name     | Priority | Description                                                                                        |
| -------------------- | -------- | -------- | -------------------------------------------------------------------------------------------------- |
| US11                 | Register | **high** | As a guest, I want to be able to register a new account so that I can become an authenticated user |
| US12                 | Login    | **high** | As a guest, I want to be able to login to my registered account                                    |

#### Authenticated

| User Story reference | Name                  | Priority   | Description                                                                                                                                     |
| -------------------- | --------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| ~~US21~~             | Edit profile          | **high**   | As an authenticated user, I want to be able to edit my profile                                                                                  |
| ~~US22~~             | Ask question          | **high**   | As an authenticated user, I want to be able to ask a question so that it can be answered                                                        |
| ~~US23~~             | Post answer           | **high**   | As an authenticated user, I want to be able to answer a question                                                                                |
| US24                 | Vote a question       | **high**   | As an authenticated user, I want to be able to upvote and downvote a question                                                                   |
| US25                 | Vote an answer        | **high**   | As an authenticated user, I want to be able to upvote and downvote an answer                                                                    |
| US26                 | Log out               | **high**   | As an authenticated user, I want to be able to log out from my account                                                                          |
| US27                 | Add comment           | **medium** | As an authenticated user, I want to be able to add a comment to a question or answer                                                            |
| ~~US28~~             | Vote a comment        | **medium** | As an authenticated user, I want to be able to upvote and downvote a comment                                                                    |
| ~~US29~~             | Edit own comments     | **medium** | As an authenticated user, I want to edit my own comments                                                                                        |
| ~~US210~~            | See notification      | **medium** | As an authenticated user, I want to be able to see my notifications so that I can be informed of relevant events                                |
| ~~US211~~            | Submit topic proposal | **medium** | As an authenticated user, I want to be able to submit a topic proposal so that a missing topic can be created                                   |
| US212                | Delete account        | **medium** | As an authenticated user, I want to be able to delete my account                                                                                |
| US213                | Receive reputation    | **medium** | As an authenticated user, I want to be able to receive 'reputation' points for participating in question threads and getting my content upvoted |
| ~~US214~~            | Add bounty            | **low**    | As an authenticated user, I want to be able to add a bounty to **any** question using my reputation                                             |
| ~~US215~~            | Propose answer edit   | **low**    | As an authenticated user, I want to be able to propose an edit to another user's answer                                                         |
| ~~US216~~            | Propose comment edit  | **low**    | As an authenticated user, I want to be able to propose an edit to another user's comment                                                        |
| ~~US217~~            | Report user           | **low**    | As an authenticated user, I want to be able to report a misbehaving user                                                                        |
| US218                | Receive achievements  | **low**    | As an authenticated user, I want to be able to receive achievements when I reach meaningful milestones                                          |

#### Author

| User Story reference | Name           | Priority   | Description                                                                                               |
| -------------------- | -------------- | ---------- | --------------------------------------------------------------------------------------------------------- |
| ~~US31~~             | Close question | **high**   | As an author, I want to be able to mark an answer to my question as accepted, closing the question thread |
| ~~US22~~             | Tag questions  | **high**   | As an author, I want to be able to tag my questions with topics                                           |
| ~~US33~~             | Edit questions | **medium** | As an author, I want to be able to edit my questions                                                      |
| ~~US34~~             | Edit tags      | **medium** | As an author, I want to be able to edit my question's tags                                                |

#### Moderator

| User Story reference | Name               | Priority   | Description                                                                                                |
| -------------------- | ------------------ | ---------- | ---------------------------------------------------------------------------------------------------------- |
| ~~US41~~             | Edit answers       | **medium** | As a moderator, I want to be able to edit a user's answer                                                  |
| ~~US42~~             | Edit questions     | **medium** | As a moderator, I want to be able to edit a user's question                                                |
| ~~US43~~             | Edit comments      | **medium** | As a moderator, I want to be able to edit a user's comment                                                 |
| ~~US44~~             | Edit question tags | **medium** | As a moderator, I want to be able to edit a question's tags (topics)                                       |
| ~~US45~~             | Accept/Reject edit | **medium** | As a moderator, I want to be able to accept or reject a user's edit proposal                               |
| ~~US46~~             | Close question     | **medium** | As a moderator, I want to close a user's question, marking it as duplicate or deleting it if inappropriate |

#### Administrator

| User Story reference | Name                           | Priority   | Description                                                                                            |
| -------------------- | ------------------------------ | ---------- | ------------------------------------------------------------------------------------------------------ |
| US51                 | View reported users            | **high**   | As an administrator, I want to be able to see a list of reported users~~                               |
| ~~US52~~             | Ban User                       | **high**   | As an administrator, I want to be able to ban a reported user                                          |
| US53                 | View topic proposals           | **medium** | As an administrator, I want to be able to view all topic proposals                                     |
| ~~US54~~             | Accept/decline topic proposals | **medium** | As an administrator, I want to be able to accept/decline topic proposals                               |
| ~~US55~~             | Remove moderator status        | **low**    | As an administrator, I want to be able to remove moderator status from an authenticated user if needed |
| ~~US56~~             | Add News                       | **low**    | As an administrator, I want to be able to add news posts to the web site's news section                |

#### 1.2. Implemented Web Resources

**Module M01**: Authentication and individual profile

| Web Resource Reference     | URL                                                       |
| -------------------------- | --------------------------------------------------------- |
| R101: Login Form           | [/login](https://lbaw2113.lbaw-prod.fe.up.pt/login)       |
| R102: Login action         | POST /login                                               |
| R103: Logout action        | POST /logout                                              |
| R104: Register form        | [/register](https://lbaw2113.lbaw-prod.fe.up.pt/register) |
| R105: Register action      | POST /register                                            |
| R106: View own profile API | [/api/user](https://lbaw2113.lbaw-prod.fe.up.pt/api/user) |
| R107: User deletion action | DELETE /user                                              |
| R108: Edit user's profile  | PATCH /user                                               |

**Module M02**: Posts

| Web Resource Reference           | URL                                                                                 |
| -------------------------------- | ----------------------------------------------------------------------------------- |
| R201: Search questions API       | [/api/questions](https://lbaw2113.lbaw-prod.fe.up.pt/api/questions)                 |
| R202: Question submission form   | [/user/ask](https://lbaw2113.lbaw-prod.fe.up.pt/user/ask)                           |
| R203: Question submission action | POST /user/ask                                                                      |
| R204: Answer submission form     | [/question/${id}/answer](https://lbaw2113.lbaw-prod.fe.up.pt/question/${id}/answer) |
| R205: Answer submission action   | PUT /question/${id}/answer                                                          |
| R206: Close question             | POST /question/${id}/close                                                          |
| R207: Get a post's score         | [/post/${id}/vote](https://lbaw2113.lbaw-prod.fe.up.pt/post/${id}/vote)             |
| R208: Vote on post               | PUT /post/${id}/vote                                                                |
| R209: Vote deletion action       | DELETE /post/${id}/vote                                                             |
| R210: Post edit form             | [/post/${id}/edit](https://lbaw2113.lbaw-prod.fe.up.pt/post/${id}/edit)             |
| R211: Post edit action           | PATCH /post/${id}/edit                                                              |
| R212: View a question API        | [/api/answers/${id}](https://lbaw2113.lbaw-prod.fe.up.pt/api/answers/${id})         |
| R213: View a comment API         | [/api/comments/${id}](https://lbaw2113.lbaw-prod.fe.up.pt/api/comments/${id})       |

**Module M03**: Other user's profiles

| Web Resource Reference      | URL                                                                |
| --------------------------- | ------------------------------------------------------------------ |
| R301: View a user's profile | [/users/{id}](https://lbaw2113.lbaw-prod.fe.up.pt/users/1)         |
| R302: Ban a User            | POST /users/{id}/ban                                               |
| R303: View a user API       | [/api/users/{id}](https://lbaw2113.lbaw-prod.fe.up.pt/api/users/1) |

**Module M04**: Administration and static pages

| Web Resource Reference             | URL                                                                   |
| ---------------------------------- | --------------------------------------------------------------------- |
| R401: View own administration page | [/administration](https://lbaw2113.lbaw-prod.fe.up.pt/administration) |
| R402: Retrieve news API            | [/api/news](https://lbaw2113.lbaw-prod.fe.up.pt/api/news)             |
| R403: Submit a news section API    | POST /api/news                                                        |

### 2. Prototype

The prototype is available [here](https://lbaw2113.lbaw-prod.fe.up.pt/)

Credentials:

- admin user: admin/123456
- moderator user: tjerrom0@deliciousdays.com/123456
- regular user: bshakespeare3@deliciousdays.com/123455

The code is available [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113)

---

## Revision history

Changes made to the first submission:

No changes were made.

---

GROUP2113, 27/04/2021

- Ana Inês Oliveira de Barros, up201806593@fe.up.pt
- João de Jesus Costa, up201806560@fe.up.pt
- João Lucas Silva Martins, up201806436@fe.up.pt (Editor)
- Ricardo Jorge Cruz Fontão, up201806317@fe.up.pt

