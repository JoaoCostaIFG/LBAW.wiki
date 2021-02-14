# ER: Requirements Specification Component

Assembling a community driven database of knowledge by asking and answering questions.

## A1: Segmentation Fault

### Goals, business context and environment

We want users to be able to ask questions from a variety of themes and have
the rest of the community answer them. This knowledge exchange would accumulate
into a knowledge database available to everyone on the web.

### Motivation

Many times, asking a question is the fastest path to get help with a problem, and
teaching is known to be an outstanding way to learn more about a topic. We decided
to aggregate these qualities into a web service that grows overtime and promotes
sharing knowledge.

### Main features

The site will have a multi criteria search tool, where users or guests (no account needed) can find questions filtered by tags/communities. Users will also be able to answer, vote
for answers/questions, earn or set bounties for a question and create new
communities through a moderated process. User participation and good conduct will be rewarded through an "achievement" system ranking te most active and helpful users on top of the leaderboards.

Users can also be moderators, which grants them permissions to: remove questions
(marking them as duplicates or inappropriate), moderate users, and accept/reject edits suggested by users. A user becomes a moderator by aquiring a certain quantity of achievements, thus showing his value as a community member.  
Moderators can only operate within a community while an administrator can moderate the entire site. Administrators are responsible for approving newly submitted communities.

### User profiles

Users are separated into groups with different permissions:

- **Administrators** - have all the privileges of access and modification in all communities (site wide).
- **Moderators** - have the privilege of deleting question and comments, closing questions (by marking them as duplicates or inappropriate), and accept/reject edits suggested by other users.
- **Registered users** - can ask and answer questions, comment, and vote (up and down) on answers and comments.
- **Guests** - can search and consult all questions, answers and comments in all communities (site wide).

---

## A2: Actors and User stories

> Brief presentation of the product.  
> Brief presentation of the artefact goals.

### 1. Actors

![Actors diagram](/static/actors_diagram.png)

| Identifier    | Description                                                                                                                                     | Examples |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| User          | Generic user that has access to public information, such as questions, answers, comments and communities                                        | n/a      |
| Visitor       | Unauthenticated user that can register itself (sign-up) or authenticate (sign-in) into the system                                               | n/a      |
| Member        | Authenticated user that can ask question, answer questions, post comments and suggest edits                                                     | ifg      |
| Owner         | Authenticated user that posted a question. This user can edit his question and select an answer has "accepted", closing the question            | nachos   |
| Administrator | Authenticated user that is responsible for various user/post moderation tasks such as accepting edits, closing questions, and deleting comments | admin    |
| OAuth API     | External OAuth API that can be used to register (sign-up)/authenticate (sign-in) into the system                                                | Gitlab   |

### 2. User Stories

> User stories organized by actor.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended structure).

#### 2.1. Actor 1

#### 2.2. Actor 2

#### 2.N. Actor n

### 3. Supplementary Requirements

> Annex including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

#### 3.2. Technical requirements

#### 3.3. Restrictions

---

## A3: User Interface Prototype

> Brief presentation of the product.  
> Brief presentation of the artefact goals.

### 1. Interface and common features

> Screenshots highlighting the main elements of the interface, for desktop and mobile.

### 2. Sitemap

> Sitemap presenting the overall structure of the web application.  
> Each screen must be identified in the sitemap.  
> Multiple pages of the same screen (e.g. student profile in SIGARRA) are presented as page stacks.

### 3. Storyboards

> Storyboards for the main use cases of the system.  
> Do not include trivial use cases.

### 4. Interfaces

> Screenshots, structured in subsections, including a reference, a description and a URL to the working version.

#### UI01: Home

#### UI02: About

### 4. Hand-made materials

> Include digitization of the hand-made materials, particularly the wireflows.

---

## Revision history

Changes made to the first submission:

1. Item 1
1. ...

---

GROUP21gg, DD/MM/2021

- Group member 1 name, email (Editor)
- Group member 2 name, email
- ...
