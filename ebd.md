# EBD: Database Specification Component

Assembling a community-driven database of knowledge by asking and answering questions.

## A4: Conceptual Data Model

This component describes the artefacts that will support the storage and retrival of information described in the requirements specification.

### 1. Class diagram

![UML conceptual data model](/static/UML.png)

---

## A5: Relational Schema, validation and schema refinement

The goal of this artefact is to present the relational schema obtained from the UML along with the SQL code.

### 1. Relational Schema

The following Relational Schema is in the compact notation. It includes the relation
schemas, attributes, domains, primary keys, foreign keys, and other integrity rules,
such as UNIQUE, DEFAULT, NOT NULL, and CHECK.

| Relation reference | Relation Compact Notation                                                                                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R01                | user(**id**, name **NN**, username **UK NN**, password **NN**, email **UK NN**, about, picture **UK**, reputation **NN DF** 0)                                             |
| R02                | moderator(**id** -> user)                                                                                                                                                  |
| R03                | administrator(**id** -> moderator)                                                                                                                                         |
| R04                | ban(**id_user** -> user, id_admin -> administrator, date **NN DF** Today **CK** date <= today, reason)                                                                     |
| R05                | news(**id**, author -> administrator **NN**, title **NN**, body, date **NN DF** Today **CK** date <= today)                                                                |
| R06                | topic_proposal(**id**, id_user -> user **NN** , id_admin -> administrator, topic_name **NN**, date **NN DF** Today **CK** date <= today, reason, accepted **NN DF** false) |
| R07                | achievement(**id**, title **NN UK**, body **NN**)                                                                                                                          |
| R08                | achieved(**id_user** -> User, **id_achievement** -> achievement, date **NN DF** Today **CK** date <= today)                                                                |
| R09                | post(**id**, id_owner -> user **NN**, body **NN**, /score **NN DF** 0, date **NN DF** Today **CK** date <= today)                                                          |
| R10                | answer(**id** -> post)                                                                                                                                                     |
| R11                | question(**id** -> post, accepted_answer -> answer, title **UK NN**, bounty **NN CK** bounty>=0 AND bounty <= 500, closed **NN DF** false                                  |
| R12                | answer_question(**id_answer** -> answer, **id_question** -> question)                                                                                                      |
| R13                | comment(**id** -> post, id_question -> question, id_answer -> answer **CK** (id_question=NULL and id_answer!=NULL) or (id_answer=NULL and id_question!=NULL)               |
| R14                | vote(**id_post** -> post, **id_user** -> user, value **CK** value=1 OR value=-1)                                                                                           |
| R15                | edit_proposal(**id**, id_post -> post **NN**, id_user -> user **NN**, id_moderator -> moderator, body **NN**, accepted **NN DF** false)                                    |
| R16                | topic(**id**, name **NN UK**)                                                                                                                                              |
| R17                | topic_question(**id_topic** -> topic, **id_question** -> question)                                                                                                         |
| R18                | report(**id_post** -> post, **reporter** -> user, date **NN DF** Today **CK** date <= today, reason, state **NN DF** Pending, reviewer -> moderator)                       |
| R19                | notification(**id**, date **NN DF** Today **CK** date <= today, title **NN**, body, recipient -> user **NN**)                                                              |
| R20                | notification_achievement(**id** -> notification, id_achievement -> achievement **NN**)                                                                                     |
| R21                | notification_post(**id** -> notification, id_post -> post **NN**)                                                                                                          |

#### 1.1 Generalisation Mapping

The E/R style was chosen to map Users, Moderators and Admins. It was chosen because
it allows hierarchization in a direct way. Ex: A moderator reviewing a topic proposal
can either be a moderator or an administrator, and this type of schema allows for
a direct and effiecent query.

The E/R style was also chosen to map Post, Quesiton, Answer and Comment, since this
generalization is overlapping and has a decent number of subclasses.

Lastly, the E/R method was used aswell when mapping the Notification hierarchy
because it is overlapping.

### 2. Domains

| Domain Name | Domain Specification                     |
| ----------- | ---------------------------------------- |
| Today       | DATE DEFAULT CURRENT_DATE                |
| ReportState | ENUM ('Pending', 'Approved', 'Rejected') |

### 3. Schema validation

To validate the Relational Schema obtained from the Conceptual Model,
all functional dependencies are identified and the normalization of all
relation schemas is accomplished.

| **TABLE R01**                | user                                                     |
|------------------------------|----------------------------------------------------------|
| **Keys**                     | { id }, { email }, { username }                          |
| **Functional Dependencies:** |                                                          |
| FD0101                       | id → {email, name, password, about, picture, reputation} |
| FD0102                       | email → {id}                                             |
| FD0103                       | username → {id}                                          |
| **NORMAL FORM**              | BCNF                                                     |

| **TABLE R02**                | moderator |
|------------------------------|-----------|
| **Keys**                     | { id }    |
| **Functional Dependencies:** | ---       |
| **NORMAL FORM**              | BCNF      |

| **TABLE R03**                | administrator |
|------------------------------|---------------|
| **Keys**                     | { id }        |
| **Functional Dependencies:** | ---           |
| **NORMAL FORM**              | BCNF          |

| **TABLE R04**                | ban                                |
|------------------------------|------------------------------------|
| **Keys**                     | { id_user }                        |
| **Functional Dependencies:** |                                    |
| FD0401                       | id_user → {id_admin, date, reason} |
| **NORMAL FORM**              | BCNF                               |

| **TABLE R05**                | news                             |
|------------------------------|----------------------------------|
| **Keys**                     | { id }                           |
| **Functional Dependencies:** |                                  |
| FD0501                       | id → {author, title, body, date} |
| **NORMAL FORM**              | BCNF                             |

| **TABLE R06**                | topic_proposal                                               |
|------------------------------|--------------------------------------------------------------|
| **Keys**                     | { id }                                                       |
| **Functional Dependencies:** |                                                              |
| FD0601                       | id → {id_user, id_admin, topic_name, date, reason, accepted} |
| **NORMAL FORM**              | BCNF                                                         |

| **TABLE R07**                | achievement        |
|------------------------------|--------------------|
| **Keys**                     | { id, title }      |
| **Functional Dependencies:** |                    |
| FD0701                       | id → {title, body} |
| FD0702                       | title → {id}       |
| **NORMAL FORM**              | BCNF               |

| **TABLE R08**                | achieved                         |
|------------------------------|----------------------------------|
| **Keys**                     | { {id_user, id_achievement} }    |
| **Functional Dependencies:** |                                  |
| FD0801                       | id_user, id_achievement → {date} |
| **NORMAL FORM**              | BCNF                             |

| **TABLE R09**                | post                               |
|------------------------------|------------------------------------|
| **Keys**                     | { id }                             |
| **Functional Dependencies:** |                                    |
| FD0901                       | id → {id_owner, body, score, date} |
| **NORMAL FORM**              | BCNF                               |

<<<<<<< HEAD
| **TABLE R10**                | vote                       |
|------------------------------|----------------------------|
=======
| **TABLE R10**                | answer |
| ---------------------------- | ------ |
| **Keys**                     | { id } |
| **Functional Dependencies:** |        |
| **NORMAL FORM**              | BCNF   |

| **TABLE R11**                | question                                      |
| ---------------------------- | --------------------------------------------- |
| **Keys**                     | { id, title }                                 |
| **Functional Dependencies:** |                                               |
| FD1401                       | id → {accepted_answer, title, bounty, closed} |
| FD1402                       | title → {id}                                  |
| **NORMAL FORM**              | BCNF                                          |

| **TABLE R12**                | answer_question              |
| ---------------------------- | ---------------------------- |
| **Keys**                     | { {id_answer, id_question} } |
| **Functional Dependencies:** |                              |
| **NORMAL FORM**              | BCNF                         |

| **TABLE R13**                | comment                       |
| ---------------------------- | ----------------------------- |
| **Keys**                     | { id }                        |
| **Functional Dependencies:** |                               |
| FD1301                       | id → {id_question, id_answer} |
| **NORMAL FORM**              | BCNF                          |

| **TABLE R14**                | vote                       |
| ---------------------------- | -------------------------- |
>>>>>>> 9b84a1d4c085f0527e7714a4809c15c2de3152d3
| **Keys**                     | { {id_post, id_user} }     |
| **Functional Dependencies:** |                            |
| FD1001                       | id_post, id_user → {value} |
| **NORMAL FORM**              | BCNF                       |

<<<<<<< HEAD
| **TABLE R11**                | edit_proposal                                         |
|------------------------------|-------------------------------------------------------|
=======
| **TABLE R15**                | edit_proposal                                         |
| ---------------------------- | ----------------------------------------------------- |
>>>>>>> 9b84a1d4c085f0527e7714a4809c15c2de3152d3
| **Keys**                     | { id }                                                |
| **Functional Dependencies:** |                                                       |
| FD1101                       | id → {id_post, id_user, id_moderator, body, accepted} |
| **NORMAL FORM**              | BCNF                                                  |

<<<<<<< HEAD
| **TABLE R12**                | answer             |
|------------------------------|--------------------|
| **Keys**                     | { id }             |
| **Functional Dependencies:** |                    |
| FD1201                       | id → {id_question} |
| **NORMAL FORM**              | BCNF               |

| **TABLE R13**                | comment                       |
|------------------------------|-------------------------------|
| **Keys**                     | { id }                        |
| **Functional Dependencies:** |                               |
| FD1301                       | id → {id_question, id_answer} |
| **NORMAL FORM**              | BCNF                          |

| **TABLE R14**                | question                                      |
|------------------------------|-----------------------------------------------|
| **Keys**                     | { id, title }                                 |
| **Functional Dependencies:** |                                               |
| FD1401                       | id → {accepted_answer, title, bounty, closed} |
| FD1402                       | title → {id}                                  |
| **NORMAL FORM**              | BCNF                                          |

| **TABLE R15**                | topic        |
|------------------------------|--------------|
=======
| **TABLE R16**                | topic        |
| ---------------------------- | ------------ |
>>>>>>> 9b84a1d4c085f0527e7714a4809c15c2de3152d3
| **Keys**                     | { id, name } |
| **Functional Dependencies:** |              |
| FD1501                       | id → {name}  |
| FD1502                       | name → {id}  |
| **NORMAL FORM**              | BCNF         |

<<<<<<< HEAD
| **TABLE R16**                | topic_question              |
|------------------------------|-----------------------------|
=======
| **TABLE R17**                | topic_question              |
| ---------------------------- | --------------------------- |
>>>>>>> 9b84a1d4c085f0527e7714a4809c15c2de3152d3
| **Keys**                     | { {id_topic, id_question} } |
| **Functional Dependencies:** | ---                         |
| **NORMAL FORM**              | BCNF                        |

| **TABLE R18**                | report                                              |
| ---------------------------- | --------------------------------------------------- |
| **Keys**                     | { {id_post, reporter} }                             |
| **Functional Dependencies:** |                                                     |
| FD1701                       | id_post, reporter → {date, reason, state, reviewer} |
| **NORMAL FORM**              | BCNF                                                |

<<<<<<< HEAD
| **TABLE R18**                | notification                        |
|------------------------------|-------------------------------------|
=======
| **TABLE R19**                | notification                        |
| ---------------------------- | ----------------------------------- |
>>>>>>> 9b84a1d4c085f0527e7714a4809c15c2de3152d3
| **Keys**                     | { id }                              |
| **Functional Dependencies:** |                                     |
| FD1801                       | id → {date, title, body, recipient} |
| **NORMAL FORM**              | BCNF                                |

<<<<<<< HEAD
| **TABLE R19**                | notification_achievement |
|------------------------------|--------------------------|
=======
| **TABLE R20**                | notification_achievement |
| ---------------------------- | ------------------------ |
>>>>>>> 9b84a1d4c085f0527e7714a4809c15c2de3152d3
| **Keys**                     | { id }                   |
| **Functional Dependencies:** |                          |
| FD1901                       | id → {id_achievement}    |
| **NORMAL FORM**              | BCNF                     |

<<<<<<< HEAD
| **TABLE R20**                | notification_post |
|------------------------------|-------------------|
=======
| **TABLE R21**                | notification_post |
| ---------------------------- | ----------------- |
>>>>>>> 9b84a1d4c085f0527e7714a4809c15c2de3152d3
| **Keys**                     | { id }            |
| **Functional Dependencies:** |                   |
| FD2001                       | id → {id_post}    |
| **NORMAL FORM**              | BCNF              |

**Justification of the BCNF:**  
The schema is in the Boyce–Codd Normal Form (BCNF) because all its
relations are also in the BCNF.

### 4. SQL Code

Below is the SQL code needed to (re)build the database. The working version can
be found [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/database/database.sql).

```sql
--- CLENUP
DROP DOMAIN IF EXISTS Today CASCADE;
DROP TYPE IF EXISTS report_state;
DROP TABLE IF EXISTS "user" CASCADE;
DROP TABLE IF EXISTS moderator CASCADE;
DROP TABLE IF EXISTS administrator CASCADE;
DROP TABLE IF EXISTS ban CASCADE;
DROP TABLE IF EXISTS news CASCADE;
DROP TABLE IF EXISTS topic_proposal CASCADE;
DROP TABLE IF EXISTS achievement CASCADE;
DROP TABLE IF EXISTS achieved CASCADE;
DROP TABLE IF EXISTS post CASCADE;
DROP TABLE IF EXISTS answer CASCADE;
DROP TABLE IF EXISTS question CASCADE;
DROP TABLE IF EXISTS answer_question;
DROP TABLE IF EXISTS comment CASCADE;
DROP TABLE IF EXISTS vote CASCADE;
DROP TABLE IF EXISTS edit_proposal CASCADE;
DROP TABLE IF EXISTS topic CASCADE;
DROP TABLE IF EXISTS topic_question CASCADE;
DROP TABLE IF EXISTS report CASCADE;
DROP TABLE IF EXISTS notification CASCADE;
DROP TABLE IF EXISTS notification_achievement CASCADE;
DROP TABLE IF EXISTS notification_post CASCADE;


-- DOMAINS
CREATE DOMAIN Today AS DATE DEFAULT CURRENT_DATE;
CREATE TYPE report_state AS ENUM ('pending', 'approved', 'rejected');

-- TABLES
-- R01
CREATE TABLE "user"(
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  username TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  about TEXT,
  picture TEXT,
  reputation INTEGER NOT NULL DEFAULT 0
);

-- R02
CREATE TABLE moderator(
  id INTEGER PRIMARY KEY,
  CONSTRAINT fk_user
    FOREIGN KEY(id)
      REFERENCES "user"(id)
);

-- R03
CREATE TABLE administrator(
  id INTEGER PRIMARY KEY,
  CONSTRAINT fk_moderator
    FOREIGN KEY(id)
      REFERENCES moderator(id)
);

-- R04
CREATE TABLE ban(
  id_user INTEGER PRIMARY KEY,
  id_admin INTEGER NOT NULL,
  "date" Today NOT NULL CHECK ("date" <= CURRENT_DATE), -- bans can't have happened in the future
  reason TEXT,
  CONSTRAINT fk_user
    FOREIGN KEY(id_user)
      REFERENCES "user"(id),
  CONSTRAINT fk_admin
    FOREIGN KEY(id_admin)
      REFERENCES Administrator(id)
);

-- R05
CREATE TABLE news(
  id SERIAL PRIMARY KEY,
  author INTEGER NOT NULL,
  title TEXT NOT NULL,
  subtitle TEXT,
  body TEXT,
  "date" Today NOT NULL CHECK ("date" <= CURRENT_DATE), -- news can't be posted in the future
  CONSTRAINT fk_author
    FOREIGN KEY(author)
      REFERENCES administrator(id)
);

-- R06
CREATE TABLE topic_proposal(
  id SERIAL PRIMARY KEY,
  id_user INTEGER NOT NULL,
  id_admin INTEGER,
  topic_name TEXT NOT NULL,
  "date" Today NOT NULL CHECK ("date" <= CURRENT_DATE), -- proposals can't have happened in the future
  reason TEXT,
  accepted boolean NOT NULL DEFAULT false,
  CONSTRAINT fk_user
    FOREIGN KEY(id_user)
      REFERENCES "user"(id),
  CONSTRAINT fk_admin
    FOREIGN KEY(id_user)
      REFERENCES administrator(id)
);

-- R07
CREATE TABLE achievement(
  id SERIAL PRIMARY KEY,
  title TEXT UNIQUE NOT NULL,
  body TEXT NOT NULL
);

-- R08
CREATE TABLE achieved(
  id_user INTEGER,
  id_achievement INTEGER,
  "date" Today NOT NULL CHECK ("date" <= CURRENT_DATE), -- achievements can't be acquired in the future
  PRIMARY KEY (id_user, id_achievement),
  CONSTRAINT fk_user
    FOREIGN KEY(id_user)
      REFERENCES "user"(id),
  CONSTRAINT fk_achievement
    FOREIGN KEY(id_achievement)
      REFERENCES achievement(id)
);

-- R09
CREATE TABLE post(
  id SERIAL PRIMARY KEY,
  id_owner INTEGER NOT NULL,
  body TEXT NOT NULL,
  score INTEGER NOT NULL DEFAULT 0,
  --  score INTEGER NOT NULL DEFAULT 0,  -- derived attribute => view
  "date" Today NOT NULL CHECK ("date" <= CURRENT_DATE), -- posts can't be made in the future
  CONSTRAINT fk_owner
    FOREIGN KEY(id_owner)
      REFERENCES "user"(id)
);

-- R10
CREATE TABLE answer(
  id INTEGER PRIMARY KEY,
  CONSTRAINT fk_post
    FOREIGN KEY(id)
      REFERENCES post(id)
);

-- R11
CREATE TABLE question(
  id INTEGER PRIMARY KEY,
  accepted_answer INTEGER,
  title TEXT UNIQUE NOT NULL,
  bounty smallint NOT NULL CHECK (
    bounty >= 0
    AND bounty <= 500
  ),
  closed boolean NOT NULL DEFAULT false,
  CONSTRAINT fk_post
    FOREIGN KEY(id)
      REFERENCES post(id),
  CONSTRAINT fk_answer
    FOREIGN KEY(accepted_answer)
      REFERENCES answer(id)
);

-- R12
CREATE TABLE answer_question(
  id_answer INTEGER,
  id_question INTEGER,
  PRIMARY KEY(id_answer, id_question),
  CONSTRAINT fk_answer
    FOREIGN KEY(id_answer)
      REFERENCES answer(id),
  CONSTRAINT fk_question
    FOREIGN KEY(id_question)
      REFERENCES question(id)
);

-- R13
CREATE TABLE comment(
  id INTEGER PRIMARY KEY,
  id_question INTEGER,
  id_answer INTEGER,
  CHECK (
    (
      id_question = NULL
      AND id_answer != NULL
    )
    OR (
      id_question != NULL
      AND id_answer = NULL
    )
  ),
  CONSTRAINT fk_post
    FOREIGN KEY(id)
      REFERENCES post(id),
  CONSTRAINT fk_question
    FOREIGN KEY(id_question)
      REFERENCES question(id),
  CONSTRAINT fk_answer
    FOREIGN KEY(id_answer)
      REFERENCES answer(id)
);

-- R14
CREATE TABLE vote(
  id_post INTEGER,
  id_user INTEGER,
  value smallint CHECK (
    value = 1
    OR value = -1
  ),
  PRIMARY KEY (id_post, id_user),
  CONSTRAINT fk_post
    FOREIGN KEY(id_post)
      REFERENCES post(id),
  CONSTRAINT fk_user
    FOREIGN KEY(id_user)
      REFERENCES "user"(id)
);

-- R15
CREATE TABLE edit_proposal(
  id SERIAL PRIMARY KEY,
  id_post INTEGER NOT NULL,
  id_user INTEGER NOT NULL,
  id_moderator INTEGER,
  body TEXT NOT NULL,
  accepted boolean NOT NULL DEFAULT false,
  CONSTRAINT fk_post
    FOREIGN KEY(id_post)
      REFERENCES post(id),
  CONSTRAINT fk_user
    FOREIGN KEY(id_user)
      REFERENCES "user"(id),
  CONSTRAINT fk_moderator
    FOREIGN KEY(id_moderator)
      REFERENCES moderator(id)
);

-- R16
CREATE TABLE topic(
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL
);

-- R17
CREATE TABLE topic_question(
  id_topic INTEGER,
  id_question INTEGER,
  PRIMARY KEY(id_topic, id_question),
  CONSTRAINT fk_topic
    FOREIGN KEY(id_topic)
      REFERENCES topic(id),
  CONSTRAINT fk_question
    FOREIGN KEY(id_question)
      REFERENCES question(id)
);

-- R18
CREATE TABLE report(
  id_post INTEGER,
  reporter INTEGER,
  "date" Today NOT NULL CHECK ("date" <= CURRENT_DATE), -- reports can't be made in the future
  reason TEXT,
  PRIMARY KEY(id_post, reporter),
  state report_state,
  reviewer INTEGER,
  CONSTRAINT fk_post
    FOREIGN KEY(id_post)
      REFERENCES post(id),
  CONSTRAINT fk_reporter
    FOREIGN KEY(reporter)
      REFERENCES "user"(id)
  CONSTRAINT fk_reviewer
    FOREIGN KEY(reviewer)
      REFERENCES "moderator"(id)
);

-- R19
CREATE TABLE notification(
  id SERIAL PRIMARY KEY,
  "date" Today NOT NULL CHECK ("date" <= CURRENT_DATE), -- can't be notified in the future
  title TEXT NOT NULL,
  body TEXT,
  recipient INTEGER,
  CONSTRAINT fk_recipient
    FOREIGN KEY(recipient)
      REFERENCES "user"(id)
);

-- R20
CREATE TABLE notification_achievement(
  id INTEGER PRIMARY KEY,
  id_achievement INTEGER NOT NULL,
  CONSTRAINT fk_notification
    FOREIGN KEY(id)
      REFERENCES notification(id),
  CONSTRAINT fk_achievement
    FOREIGN KEY(id_achievement)
      REFERENCES achievement(id)
);

-- R21
CREATE TABLE notification_post(
  id INTEGER PRIMARY KEY,
  id_post INTEGER NOT NULL,
  CONSTRAINT fk_notification
    FOREIGN KEY(id)
      REFERENCES notification(id),
  CONSTRAINT fk_post
    FOREIGN KEY(id_post)
      REFERENCES post(id)
);

```

---

## A6: Indexes, triggers, user functions, transactions and population

> Brief presentation of the artefact goals.

### 1. Database Workload

> A study of the predicted system load (database load), organized in subsections.

#### 1.1. Tuple Estimation

> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
| ---------------------- | ----------------- | ---------------------- | -------------------- | -------- | --- | ---------------- |
| R01                    | Table1            | units                  | dozens               | hundreds | etc | order per time   |
| R02                    | Table2            | units                  | dozens               | hundreds | etc | dozens per month |
| R03                    | Table3            | units                  | dozens               | hundreds | etc | hundreds per day |
| R04                    | Table4            | units                  | dozens               | hundreds | etc | no growth        |

#### 1.2. Frequent Queries

> Post related queries

| **Query**       | SELECT01                 |
|-----------------|--------------------------|
| **Description** | Search question by topic |
| **Frequency**   | magnitude per time       |
| `SQL code`      |                          |
```sql
  SELECT question.id, question.title
  FROM question JOIN topic_question
    ON(question.id = topic_question.id_question)
  WHERE question.id = $questionId;
```

| **Query**       | SELECT02                   |
|-----------------|----------------------------|
| **Description** | Search question by content |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
  SELECT post.id, question.title, ts_rank_cd(textsearch, query) AS rank
  FROM question, post ON(question.id = post.id)
    to_tsquery($search) AS query, to_tsvector(question.title || ' ' || post.body) AS textsearch
  WHERE query @@ textsearch ORDER BY rank DESC;
```

| **Query**       | SELECT03                   |
|-----------------|----------------------------|
| **Description** | Get answers of a question  |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
SELECT answer.id, post.body, post.date
FROM answer 
	JOIN answer_question
    	ON(answer_question.id_answer = answer.id)
	JOIN post ON post.id = answer.id
WHERE answer_question.id_question = $idQuestion;
```

| **Query**       | SELECT04                   |
|-----------------|----------------------------|
| **Description** | Get comments of a question |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
  SELECT comment.id, comment_post.body
  FROM comment JOIN post AS comment_post USING(id)
  WHERE comment.id_question = $idQuestion;
```

| **Query**       | SELECT05                   |
|-----------------|----------------------------|
| **Description** | Get comments of an answer  |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
  SELECT comment.id, comment_post.body
  FROM comment JOIN post AS comment_post USING(id)
  WHERE comment.id_answer = $idAnswer
```

> User Related Queries

| **Query**       | SELECT06                   |
|-----------------|----------------------------|
| **Description** | Get User Information |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
  SELECT id, name, username, email, about, picture, reputation
  FROM "user"
  WHERE "user".id = $userId;
```

| **Query**       | SELECT07                   |
|-----------------|----------------------------|
| **Description** | Get User Achievements      |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
  SELECT achievement.title, achievement.body
  FROM Achievement 
    JOIN Achieved ON (Achievement.id = Achieved.id_achievement)
  WHERE user_id = $userId;
```

| **Query**       | SELECT08                   |
|-----------------|----------------------------|
| **Description** | Get User Achievements      |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
  SELECT achievement.title, achievement.body
  FROM Achievement 
    JOIN Achieved ON (Achievement.id = Achieved.id_achievement)
  WHERE user_id = $userId;
```

| **Query**       | SELECT09                   |
|-----------------|----------------------------|
| **Description** | Get User Notifications     |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
SELECT id, title, body
FROM notification
WHERE notification.recipient = $userId;
```

| **Query**       | SELECT10                   |
|-----------------|----------------------------|
| **Description** | Get Pending Topic Proposals |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
SELECT id, topic_name, date, reason
FROM topic_proposal
WHERE accepted = false;
```

| **Query**       | SELECT11                   |
|-----------------|----------------------------|
| **Description** | Get All Pending Reports |
| **Frequency**   | magnitude per time         |
| `SQL code`      |                            |
```sql
SELECT id_post, reporter, date, reason
FROM report
WHERE state = 'Pending';
```

#### 1.3. Frequent Updates

> Most important updates (INSERT, UPDATE, DELETE) and their frequency.

| **Query**       | UPDATE01                               |
|-----------------|----------------------------------------|
| **Description** | One sentence describing the query goal |
| **Frequency**   | magnitude per time                     |
| `SQL code`      |                                        |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                  |
|---------------------|----------------------------------------|
| **Related queries** | SELECT01, ...                          |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Cardinality**     | Attribute cardinality: low/medium/high |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`          |                                        |

#### 2.2. Full-text Search Indices

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.

| **Index**           | IDX01                                |
|---------------------|--------------------------------------|
| **Related queries** | SELECT01, ...                        |
| **Relation**        | Relation where the index is applied  |
| **Attribute**       | Attribute where the index is applied |
| **Type**            | B-tree, Hash, GiST or GIN            |
| **Clustering**      | Clustering of the index              |
| **Justification**   | Justification for the proposed index |
| `SQL code`          |                                      |

### 3. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.

| **Trigger**     | TRIGGER01                                                               |
|-----------------|-------------------------------------------------------------------------|
| **Description** | Trigger description, including reference to the business rules involved |
| `SQL code`      |                                                                         |

### 4. Transactions

> Transactions needed to assure the integrity of the data.

| SQL Reference       | Transaction Name                    |
|---------------------|-------------------------------------|
| Justification       | Justification for the transaction.  |
| Isolation level     | Isolation level of the transaction. |
| `Complete SQL Code` |                                     |

### 5. Complete SQL Code

> The database script must also include the SQL to populate a database with test data with an amount of tuples suitable for testing and with plausible values for the fields of the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.

#### 5.1. Database schema

#### 5.2. Database population

---

## Revision history

Changes made to the first submission:

1. Item 1
1. ..

---

GROUP2113, 18/04/2021

- Ana Inês Oliveira de Barros, up201806593@fe.up.pt
- João de Jesus Costa, up201806560@fe.up.pt
- João Lucas Silva Martins, up201806436@fe.up.pt
- Ricardo Jorge Cruz Fontão, up201806317@fe.up.pt (Editor)
