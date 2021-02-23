# ER: Requirements Specification Component

Assembling a community-driven database of knowledge by asking and answering questions.

## A1: Segmentation Fault

We want users to be able to ask questions from a variety of themes and have
the rest of the community answer them. This knowledge exchange would accumulate
into a knowledge database available to everyone on the web.

Many times, asking a question is the fastest path to get help with a problem, and
teaching is known to be an outstanding way to learn more about a topic. We decided
to aggregate these qualities into a web service that grows over time and promotes
sharing knowledge.

The site will have a multi-criteria search tool, where users or guests (no account needed) can find questions filtered by tags/communities. Users will also be able to answer, vote
for answers/questions, earn or set bounties for a question and create new
communities through a moderated process. User participation and good conduct will be rewarded through an "achievement" system ranking the most active and helpful users on top of the leaderboards.

Users can also be moderators, which grants them permissions to: remove questions
(marking them as duplicates or inappropriate), moderate users, and accept/reject edits suggested by users. A user becomes a moderator by acquiring a certain quantity of achievements, thus showing one's value as a community member.  
Moderators can only operate within a community while an administrator can moderate the entire site. Administrators are responsible for approving newly submitted communities.

Users are separated into groups with different permissions. **Moderators** have the privilege of deleting questions and comments, closing questions (by marking them as duplicates or inappropriate), and accept/reject edits suggested by other users while **Administrators** have all the privileges of access and modification in all communities (site-wide). **Registered users** can ask and answer questions, comment, and vote (up and down) on answers and comments. **Guests** can search and consult all questions, answers, and comments in all communities (site-wide).

---

## A2: Actors and User stories

This section contextualizes the different actors that will access our system and the functionalities they'll have access to. The business rules, technical requirements, and restrictions of the project are also described in this section.

### 1. Actors

![Actors diagram](/static/actors_diagram.png)

| Identifier    | Description                                                                                                                                                        | Examples |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| User          | Generic user that has access to public information, such as questions, answers, comments, and communities                                                          | n/a      |
| Guest         | Unauthenticated user that can register itself (sign-up) or authenticate (sign-in) into the system                                                                  | n/a      |
| Member        | Authenticated user that can ask questions, answer questions, post comments, and suggest edits                                                                      | ifg      |
| Owner         | Authenticated user that posted a question. This user can edit his question and select an answer that has "accepted", closing the question                          | nachos   |
| Moderator     | Authenticated user that is responsible for various user/post moderation tasks such as accepting edits, closing questions, and deleting comments inside a community | fogao    |
| Administrator | Authenticated user that can perform all moderation activities in all communities                                                                                   | admin    |
| OAuth API     | External OAuth API that can be used to register (sign-up)/authenticate (sign-in) into the system                                                                   | Gitlab   |

### 2. User Stories

Here are presented detailed descriptions of the planned functionalities for each actor alongside its priority for the end product.

#### User

| Identifier | Name               | Priority   | Description                                                                                 |
| ---------- | ------------------ | ---------- | ------------------------------------------------------------------------------------------- |
| US01       | View Questions     | **high**   | As a user, I want to be able to see all questions                                           |
| US02       | View Profile       | **high**   | As a user, I want to be able to see members' profiles                                       |
| US03       | Filter Question    | **high**   | As a user, I want to be able to filter questions so that I can find one that interests me   |
| US04       | View Communities   | **medium** | As a user, I want to be able to see all communities                                         |
| US05       | View Leaderboard   | **medium** | As a user, I want to be able to see a community's achievements leaderboard                  |
| US06       | Filter Communities | **medium** | As a user, I want to be able to filter communities so that I can find one that interests me |

#### Guest

| Identifier | Name     | Priority | Description                                                                           |
| ---------- | -------- | -------- | ------------------------------------------------------------------------------------- |
| US11       | Register | **high** | As a guest, I want to be able to register a new account so that I can become a member |
| US12       | Login    | **high** | As a guest, I want to be able to login to my registered account                       |

#### Member

| Identifier | Name                             | Priority   | Description                                                                                              |
| ---------- | -------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------- |
| US21       | Edit Profile                     | **high**   | As a member, I want to be able to edit my profile                                                        |
| US22       | Ask Question                     | **high**   | As a member, I want to be able to ask a question so that it can be answered                              |
| US23       | Add Comment                      | **high**   | As a member, I want to be able to add a comment to a question or to an answer                            |
| US24       | Answer Question                  | **high**   | As a member, I want to be able to answer a question                                                      |
| US25       | Upvote Question/Answer/Comment   | **high**   | As a member, I want to be able to upvote a question/answer/comment that I find relevant                  |
| US26       | Downvote Question/Answer/Comment | **high**   | As a member, I want to be able to downvote a question/answer/comment that I find irrelevant              |
| US27       | Log out                          | **high**   | As a member, I want to be able to log out from my account                                                |
| US28       | See Notification                 | **medium** | As a member, I want to be able to see my notifications so that I can be informed of relevant events      |
| US29       | Submit community proposal        | **medium** | As an owner, I want to be able to submit a community proposal so that a missing community can be created |
| US210      | Delete account                   | **medium** | As a member, I want to be able to delete my account                                                      |
| US211      | Add Bounty                       | **low**    | As a member, I want to be able to add a bounty to **any** question                                       |
| US212      | Propose Answer Edit              | **low**    | As a member, I want to be able to propose an edit to another user's answer                               |
| US213      | Propose Comment Edit             | **low**    | As a member, I want to be able to propose an edit to another user's comment                              |
| US214      | Edit Own Comments                | **low**    | As a member, I want to edit my own comments                                                              |
| US215      | Report user                      | **low**    | As a member, I want to be able to report a misbehaved user                                               |

#### Owner

| Identifier | Name           | Priority | Description                                                                                              |
| ---------- | -------------- | -------- | -------------------------------------------------------------------------------------------------------- |
| US31       | Close Question | **high** | As an owner, I want to be able to mark an answer to my question as accepted, closing the question thread |
| US32       | Edit Questions | **low**  | As an owner, I want to be able to edit my questions                                                      |

#### Moderator

| Identifier | Name               | Priority   | Description                                                                                                                  |
| ---------- | ------------------ | ---------- | ---------------------------------------------------------------------------------------------------------------------------- |
| US41       | Edit Answers       | **medium** | As a moderator, I want to be able to edit a user's answer from my community                                                  |
| US42       | Edit Questions     | **medium** | As a moderator, I want to be able to edit a user's question from my community                                                |
| US43       | Edit Comments      | **medium** | As a moderator, I want to be able to edit a user's comment from my community                                                 |
| US44       | Accept/Reject Edit | **medium** | As a moderator, I want to be able to accept or reject a user's edit proposal from my community                               |
| US45       | Close Question     | **medium** | As a moderator, I want to close a user's question from my community, marking it as duplicate or deleting it if inappropriate |

#### Administrator

| Identifier | Name                       | Priority   | Description                                                    |
| ---------- | -------------------------- | ---------- | -------------------------------------------------------------- |
| US51       | View community proposals   | **medium** | As an admin, I want to be able to view all community proposals |
| US52       | Accept community proposals | **medium** | As an admin, I want to be able to accept community proposals   |
| US53       | Ban User                   | **low**    | As an admin, I want to be able to ban a user                   |

### 3. Supplementary Requirements

#### 3.1. Business rules

A business rule defines or constrains one aspect of the business, with the intention of asserting business structure or influencing business behavior.

| Identifier | Name                   | Description                                                                                                                                                                      |
| ---------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BR01       | Question Ownership     | Only the user who posted a question can mark an answer for that question as the correct answer                                                                                   |
| BR02       | Closing question       | A question is only closed in three cases: it has an answer marked as correct, it was marked as duplicate or it was marked as inappropriate                                       |
| BR03       | Single accepted answer | A question can only have one accepted answer                                                                                                                                     |
| BR04       | Account deletion       | When a user deletes its account, its questions, answers, and comments are still kept in the system and publicly available. Only his profile and personal information are deleted |
| BR05       | Date progression       | Exit/end dates need to be greater than or equal to entry/start dates                                                                                                             |
| BR06       | Self voting            | A user cannot vote on its own questions, answers, or comments                                                                                                                    |
| BR07       | Self-moderation        | A user cannot perform moderation activities on its own questions.                                                                                                                |

#### 3.2. Technical requirements

Technical requirements are concerned with the technical aspects that the system must meet, such as performance-related issues, reliability issues, and availability issues.

| Identifier | Name            | Description                                                                                                                                                        |
| ---------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| TR01       | Availability    | The system must be available 99 percent of the time in each 24-hour period                                                                                         |
| TR02       | Accessibility   | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use                        |
| TR03       | Usability       | The system should be simple and easy to use                                                                                                                        |
| TR04       | Performance     | The system should have response times shorter than 2s to ensure the user's attention                                                                               |
| TR05       | Web application | The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3, and PHP)                                                        |
| TR06       | Portability     | The server-side system should work across multiple platforms (Linux, Mac OS, etc.)                                                                                 |
| TR07       | Database        | The PostgreSQL database management system must be used                                                                                                             |
| TR08       | Security        | The system shall protect information from unauthorized access through the use of an authentication and verification system                                         |
| TR09       | Robustness      | The system must be prepared to handle and continue operating when runtime errors occur                                                                             |
| TR10       | Scalability     | The system must be prepared to deal with the growth in the number of users and their actions                                                                       |
| TR11       | Ethics          | The system must respect the ethical principles in software development (for example, the password must be stored encrypted to ensure that only the owner knows it) |
| TR12       | Delivery        | The product shall be delivered in a pre-configured Docker image                                                                                                    |

Of these, the most important are: Accessibility (TR02), Usability (TR03), and Scalability (TR10).
We should focus on these because the web app should be accessible to everyone in spite of any
disabilities they might have. The web app will grow faster the more users we have,
so we need to be able to keep up with the growth.

#### 3.3. Restrictions

A restriction on the design limits the degree of freedom in the search for a solution.

| Identifier | Name     | Description                                                             |
| ---------- | -------- | ----------------------------------------------------------------------- |
| C01        | Deadline | The system should be ready to be used at the end of the second semester |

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
