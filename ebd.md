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
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R01                | user(**id**, name **NN**, username **UK NN**, password **NN**, email **UK NN**, about, picture **UK**)                                                                     |
| R02                | moderator(**id** -> user)                                                                                                                                                  |
| R03                | administrator(**id** -> moderator)                                                                                                                                         |
| R04                | ban(**id_user** -> user, id_admin -> administrator, date **NN DF** Today **CK** date <= today, reason)                                                                     |
| R05                | news(**id**, author -> administrator **NN**, title **NN**, body, date **NN DF** Today **CK** date <= today)                                                                |
| R06                | topic_proposal(**id**, id_user -> user **NN** , id_admin -> administrator, topic_name **NN**, date **NN DF** Today **CK** date <= today, reason, accepted **NN DF** false) |
| R07                | achievement(**id**, title **NN UK**, body **NN**)                                                                                                                          |
| R08                | achieved(**id_user** -> User, **id_achievement** -> achievement, date **NN DF** Today **CK** date <= today)                                                                |
| R09                | post(**id**, id_owner -> user **NN**, body **NN**, date **NN DF** Today **CK** date <= today)                                                                              |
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
|-------------|------------------------------------------|
| Today       | DATE DEFAULT CURRENT_DATE                |
| ReportState | ENUM ('Pending', 'Approved', 'Rejected') |

### 3. Schema validation

To validate the Relational Schema obtained from the Conceptual Model,
all functional dependencies are identified and the normalization of all
relation schemas is accomplished.

| **TABLE R01**                | user                                         |
|------------------------------|----------------------------------------------|
| **Keys**                     | { id }, { email }, { username }              |
| **Functional Dependencies:** |                                              |
| FD0101                       | id → {email, name, password, about, picture} |
| FD0102                       | email → {id}                                 |
| FD0103                       | username → {id}                              |
| **NORMAL FORM**              | BCNF                                         |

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

| **TABLE R09**                | post                        |
|------------------------------|-----------------------------|
| **Keys**                     | { id }                      |
| **Functional Dependencies:** |                             |
| FD0901                       | id → {id_owner, body, date} |
| **NORMAL FORM**              | BCNF                        |

| **TABLE R10**                | answer |
|------------------------------|--------|
| **Keys**                     | { id } |
| **Functional Dependencies:** |        |
| **NORMAL FORM**              | BCNF   |

| **TABLE R11**                | question                                      |
|------------------------------|-----------------------------------------------|
| **Keys**                     | { id, title }                                 |
| **Functional Dependencies:** |                                               |
| FD1401                       | id → {accepted_answer, title, bounty, closed} |
| FD1402                       | title → {id}                                  |
| **NORMAL FORM**              | BCNF                                          |

| **TABLE R12**                | answer_question              |
|------------------------------|------------------------------|
| **Keys**                     | { {id_answer, id_question} } |
| **Functional Dependencies:** |                              |
| **NORMAL FORM**              | BCNF                         |

| **TABLE R13**                | comment                       |
|------------------------------|-------------------------------|
| **Keys**                     | { id }                        |
| **Functional Dependencies:** |                               |
| FD1301                       | id → {id_question, id_answer} |
| **NORMAL FORM**              | BCNF                          |

| **TABLE R14**                | vote                       |
|------------------------------|----------------------------|
| **Keys**                     | { {id_post, id_user} }     |
| **Functional Dependencies:** |                            |
| FD1001                       | id_post, id_user → {value} |
| **NORMAL FORM**              | BCNF                       |

| **TABLE R15**                | edit_proposal                                         |
|------------------------------|-------------------------------------------------------|
| **Keys**                     | { id }                                                |
| **Functional Dependencies:** |                                                       |
| FD1101                       | id → {id_post, id_user, id_moderator, body, accepted} |
| **NORMAL FORM**              | BCNF                                                  |

| **TABLE R16**                | topic        |
|------------------------------|--------------|
| **Keys**                     | { id, name } |
| **Functional Dependencies:** |              |
| FD1501                       | id → {name}  |
| FD1502                       | name → {id}  |
| **NORMAL FORM**              | BCNF         |

| **TABLE R17**                | topic_question              |
|------------------------------|-----------------------------|
| **Keys**                     | { {id_topic, id_question} } |
| **Functional Dependencies:** | ---                         |
| **NORMAL FORM**              | BCNF                        |

| **TABLE R18**                | report                                              |
|------------------------------|-----------------------------------------------------|
| **Keys**                     | { {id_post, reporter} }                             |
| **Functional Dependencies:** |                                                     |
| FD1701                       | id_post, reporter → {date, reason, state, reviewer} |
| **NORMAL FORM**              | BCNF                                                |

| **TABLE R19**                | notification                        |
|------------------------------|-------------------------------------|
| **Keys**                     | { id }                              |
| **Functional Dependencies:** |                                     |
| FD1801                       | id → {date, title, body, recipient} |
| **NORMAL FORM**              | BCNF                                |

| **TABLE R20**                | notification_achievement |
|------------------------------|--------------------------|
| **Keys**                     | { id }                   |
| **Functional Dependencies:** |                          |
| FD1901                       | id → {id_achievement}    |
| **NORMAL FORM**              | BCNF                     |

| **TABLE R21**                | notification_post |
|------------------------------|-------------------|
| **Keys**                     | { id }            |
| **Functional Dependencies:** |                   |
| FD2001                       | id → {id_post}    |
| **NORMAL FORM**              | BCNF              |

**Justification of the BCNF:**  
The schema is in the Boyce–Codd Normal Form (BCNF) because all its
relations are also in the BCNF.

---

## A6: Indexes, triggers, user functions, transactions and population

This artefact contains tuple estimations, the most frequent queries, most frequent updates, indices, triggers and transactions.

### 1. Database Workload

#### 1.1. Tuple Estimation

| **Relation reference** | **Relation Name**        | **Order of magnitude** | **Estimated growth** |
|------------------------|--------------------------|------------------------|----------------------|
| R01                    | user                     | tens of thousands      | dozens per day       |
| R02                    | moderator                | hundreds               | units per week       |
| R03                    | administrator            | dozens                 | units per month      |
| R04                    | ban                      | hundreds               | units per week       |
| R05                    | news                     | dozens                 | units per month      |
| R06                    | topic_proposal           | hundreds               | units per week       |
| R07                    | achievement              | dozens                 | units per year       |
| R08                    | achieved                 | tens of thousands      | units per day        |
| R09                    | post                     | hundreds of thousands  | dozens per day       |
| R10                    | answer                   | tens of thousands      | dozens per day       |
| R11                    | question                 | tens of thousands      | dozens per day       |
| R12                    | answer_question          | tens of thousands      | units per day        |
| R13                    | comment                  | tens of thousands      | units per day        |
| R14                    | vote                     | hundreds of thousands  | hundreds per day     |
| R15                    | edit_proposal            | hundreds               | units per day        |
| R16                    | topic                    | hundreds               | units per month      |
| R17                    | topic_question           | tens of thousands      | dozens per day       |
| R18                    | report                   | thousands              | units per day        |
| R19                    | notification             | hundreds of thousands  | hundreds per day     |
| R20                    | notification_achievement | hundreds of thousands  | dozens per day       |
| R21                    | notification_post        | tens of thousands      | dozens per day       |

#### 1.2. Frequent Queries

> Post related queries

| **Query**       | SELECT01                 |
|-----------------|--------------------------|
| **Description** | Search question by topic |
| **Frequency**   | hundreds per day         |

```sql
SELECT question.id, question.title
FROM question JOIN topic_question
  ON(question.id = topic_question.id_question)
WHERE question.id = $questionId;
```

| **Query**       | SELECT02                   |
|-----------------|----------------------------|
| **Description** | Search question by content |
| **Frequency**   | hundreds per day           |

```sql
SELECT post.id, question.title, ts_rank_cd(textsearch, query) AS rank
FROM question, post ON(question.id = post.id)
  to_tsquery($search) AS query, to_tsvector(question.title || ' ' || post.body) AS textsearch
WHERE query @@ textsearch ORDER BY rank DESC;
```

| **Query**       | SELECT03                  |
|-----------------|---------------------------|
| **Description** | Get answers of a question |
| **Frequency**   | hundreds per day          |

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
| **Frequency**   | hundreds per day           |

```sql
SELECT comment.id, comment_post.body
FROM comment JOIN post AS comment_post USING(id)
WHERE comment.id_question = $idQuestion;
```

| **Query**       | SELECT05                  |
|-----------------|---------------------------|
| **Description** | Get comments of an answer |
| **Frequency**   | hundreds per day          |

```sql
SELECT comment.id, comment_post.body
FROM comment JOIN post AS comment_post USING(id)
WHERE comment.id_answer = $idAnswer
```

> User Related Queries

| **Query**       | SELECT06             |
|-----------------|----------------------|
| **Description** | Get User Information |
| **Frequency**   | hundreds per day     |

```sql
SELECT id, name, username, email, about, picture, reputation
FROM "user"
WHERE "user".id = $userId;
```

| **Query**       | SELECT07              |
|-----------------|-----------------------|
| **Description** | Get User Achievements |
| **Frequency**   | dozens per month      |

```sql
SELECT achievement.title, achievement.body
FROM Achievement
  JOIN Achieved ON (Achievement.id = Achieved.id_achievement)
WHERE user_id = $userId;
```

| **Query**       | SELECT08               |
|-----------------|------------------------|
| **Description** | Get User Notifications |
| **Frequency**   | hundreds per month     |

```sql
SELECT id, title, body
FROM notification
WHERE notification.recipient = $userId;
```

| **Query**       | SELECT09                    |
|-----------------|-----------------------------|
| **Description** | Get Pending Topic Proposals |
| **Frequency**   | dozens per month            |

```sql
SELECT id, topic_name, date, reason
FROM topic_proposal
WHERE accepted = false;
```

| **Query**       | SELECT10                |
|-----------------|-------------------------|
| **Description** | Get All Pending Reports |
| **Frequency**   | dozens per month        |

```sql
SELECT id_post, reporter, date, reason
FROM report
WHERE state = 'Pending';
```

| **Query**       | SELECT11                          |
|-----------------|-----------------------------------|
| **Description** | Get All Posts within a date range |
| **Frequency**   | dozens per day                    |

```sql
SELECT body, score, date
FROM Post
WHERE date between $start_date AND $end_date
```

| **Query**       | SELECT12                |
|-----------------|-------------------------|
| **Description** | Get All Posts of a User |
| **Frequency**   | dozens per day          |

```sql
SELECT body, score, date
FROM Post
WHERE id_owner = $id_user;
```

#### 1.3. Frequent Updates

| **Query**       | UPDATE01                               |
|-----------------|----------------------------------------|
| **Description** | Votes on a post                        |
| **Frequency**   | hundreds per day                       |

```sql
INSERT INTO vote (id_post, id_user, value) VALUES
  ($id_post, $id_user, $value)
```


| **Query**       | UPDATE02                               |
|-----------------|----------------------------------------|
| **Description** | Accept an answer                       |
| **Frequency**   | dozens per month                       |

```sql
UPDATE question SET
  accepted_answer = $accepted_answer, closed = TRUE
  WHERE id = $id
```


| **Query**       | UPDATE03                               |
|-----------------|----------------------------------------|
| **Description** | Update user information                |
| **Frequency**   | dozens per month                       |

```sql
UPDATE "user" SET
  name = $name, about = $about, picture = $picture
  WHERE id = $id
```

| **Query**       | UPDATE04                               |
|-----------------|----------------------------------------|
| **Description** | Update vote                            |
| **Frequency**   | hundreds per day                       |

```sql
UPDATE vote SET
  value = $value
  WHERE id_post = $id_post AND id_user = $id_user
```

| **Query**       | INSERT01                               |
|-----------------|----------------------------------------|
| **Description** | Creates new post                       |
| **Frequency**   | dozens per day                         |

```sql
INSERT INTO post (id_owner, body) VALUES
  ($id_user, $body)
```

| **Query**       | INSERT02                               |
|-----------------|----------------------------------------|
| **Description** | Create new question                    |
| **Frequency**   | dozens per day                         |

```sql
INSERT INTO question (id, title, bounty) VALUES
  ($id, $title, $bounty)
```

| **Query**       | INSERT03                               |
|-----------------|----------------------------------------|
| **Description** | Create new answer                      |
| **Frequency**   | dozens per day                         |

```sql
INSERT INTO answer (id) VALUES
  ($id)
```

| **Query**       | INSERT04                               |
|-----------------|----------------------------------------|
| **Description** | Create new comment to a question       |
| **Frequency**   | units per day                          |

```sql
INSERT INTO comment (id, id_question) VALUES
  ($id, $id_question)
```

| **Query**       | INSERT05                               |
|-----------------|----------------------------------------|
| **Description** | Create new comment to an answer        |
| **Frequency**   | units per day                          |

```sql
INSERT INTO comment (id, id_answer) VALUES
  ($id, $id_answer)
```

| **Query**       | INSERT06                               |
|-----------------|----------------------------------------|
| **Description** | New user registered*                   |
| **Frequency**   | dozens per day                         |

```sql
INSERT INTO "user" (name, username, password, email) VALUES
  ($username, $username, $password, $email)
```
**When a user registers an account, the name of the account is by default the users' username*

| **Query**       | DELETE01                               |
|-----------------|----------------------------------------|
| **Description** | Delete vote                            |
| **Frequency**   | units per day                          |

```sql
DELETE FROM vote
  WHERE id_post = $id_post AND id_user = $id_user
```

| **Query**       | DELETE02                               |
|-----------------|----------------------------------------|
| **Description** | Delete post                            |
| **Frequency**   | units per day                          |

```sql
DELETE FROM post
  WHERE id = $id
```


### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                                                       |
|---------------------|-----------------------------------------------------------------------------|
| **Related queries** | SELECT11                                                                    |
| **Relation**        | post                                                                        |
| **Attribute**       | date                                                                        |
| **Type**            | B-tree                                                                      |
| **Cardinality**     | high                                                                        |
| **Clustering**      | No                                                                          |
| **Justification**   | To allow the search of post by range faster; B-Tree to allow ranged queries |
| `SQL code`          | CREATED INDEX date_index ON post USING btree(date)                          |

| **Index**           | IDX02                                                                                                                     |
|---------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT03                                                                                                                  |
| **Relation**        | answer_question                                                                                                           |
| **Attribute**       | id_question                                                                                                               |
| **Type**            | Hash                                                                                                                      |
| **Cardinality**     | medium                                                                                                                    |
| **Clustering**      | Yes                                                                                                                       |
| **Justification**   | To allow searching for all answers of a specific question; Used when loading a question page, so executed very frequently |
| `SQL code`          | CREATE INDEX question_index ON answer_question USING hash(id_question)                                                         |

| **Index**           | IDX03                                                                                          |
|---------------------|------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT12                                                                                       |
| **Relation**        | post                                                                                           |
| **Attribute**       | id_owner                                                                                       |
| **Type**            | Hash                                                                                           |
| **Cardinality**     | high                                                                                           |
| **Clustering**      | No                                                                                             |
| **Justification**   | To allow searching for all posts of a given user. Highly used when requesting a user's profile |
| `SQL code`          | CREATE INDEX owner_index ON post USING hash(id_owner)                                                  |

| **Index**           | IDX04                                                                                                 |
|---------------------|-------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT08                                                                                              |
| **Relation**        | achieved                                                                                              |
| **Attribute**       | user_id                                                                                               |
| **Type**            | Hash                                                                                                  |
| **Cardinality**     | high                                                                                                  |
| **Clustering**      | No                                                                                                    |
| **Justification**   | To allow searching for all achievements of a given user. Highly used when requesting a user's profile |
| `SQL code`          | CREATE INDEX user_index ON achieved USING hash(user_id)                                                                                  |

| **Index**           | IDX05                                                                          |
|---------------------|--------------------------------------------------------------------------------|
| **Related queries** | SELECT11                                                                       |
| **Relation**        | report                                                                         |
| **Attribute**       | state                                                                          |
| **Type**            | Hash                                                                           |
| **Cardinality**     | Small                                                                          |
| **Clustering**      | No                                                                             |
| **Justification**   | To allow searching for all pending reports. Highly used on the moderation page |
| `SQL code`          | CREATE INDEX state_index ON report USING hash(state) |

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

| **Trigger**     | TRIGGER01                                                               |
|-----------------|-------------------------------------------------------------------------|
| **Description** | The score of a post is the sum of its votes                             |

```sql
CREATE OR REPLACE FUNCTION score()
RETURNS TRIGGER
AS $$
  DECLARE
    val integer;
    post_id integer;
  BEGIN
    IF (TG_OP = 'DELETE') THEN
      val := -OLD.value;
      post_id := OLD.id_post;
    ELSIF (TG_OP = 'UPDATE') THEN
      val := -OLD.value + NEW.value;
      post_id := NEW.id_post;
    ELSIF (TG_OP = 'INSERT') THEN
      val := NEW.value;
      post_id := NEW.id_post;
    END IF;

    UPDATE post
    SET score = score + val
    WHERE id = post_id;
    RETURN NULL; -- result is ignored since this is an AFTER trigger
  END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS update_score ON vote CASCADE;
CREATE TRIGGER update_score
  AFTER DELETE OR INSERT OR UPDATE
  ON vote
  FOR EACH ROW EXECUTE FUNCTION score();
```

| **Trigger**     | TRIGGER02                                                               |
|-----------------|-------------------------------------------------------------------------|
| **Description** | The reputation of a user depends on the score of their posts            |

```sql
CREATE OR REPLACE FUNCTION reputation()
RETURNS TRIGGER
AS $$
  DECLARE
    val integer;
    owner_id integer;
  BEGIN
    IF (TG_OP = 'DELETE') THEN
      val := -OLD.reputation;
      owner_id := OLD.id_owner;
    ELSIF (TG_OP = 'UPDATE') THEN
      val := -OLD.reputation + NEW.reputation;
      owner_id := NEW.id_owner;
    ELSIF (TG_OP = 'INSERT') THEN
      val := NEW.value;
      owner_id := NEW.id_owner;
    END IF;

    UPDATE "user"
    SET reputation = reputation + val
    WHERE id = owner_id;

    RETURN NULL; -- result is ignored since this is an AFTER trigger
  END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS update_reputation ON post CASCADE;
CREATE TRIGGER update_reputation
AFTER DELETE OR INSERT OR UPDATE
OF score ON post
FOR EACH ROW EXECUTE FUNCTION reputation();
```

| **Trigger**     | TRIGGER03                                                               |
|-----------------|-------------------------------------------------------------------------|
| **Description** | ??? |

```sql
CREATE OR REPLACE FUNCTION user_search_update()
RETURNS TRIGGER
AS $$
  BEGIN
  IF (TG_OP = 'INSERT') THEN
    NEW.username_tsv = to_tsvector('english', NEW.username);
  ELSIF (TG_OP = 'UPDATE') THEN
    IF NEW.username <> OLD.username THEN
      NEW.username = to_tsvector('english', NEW.username);
    END IF;
  END IF;

  RETURN NEW;
  END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS user_search_update_trigger ON "user" CASCADE;
  CREATE TRIGGER user_search_update_trigger
  BEFORE INSERT OR UPDATE
  ON "user"
  FOR EACH ROW EXECUTE FUNCTION user_search_update();
```

| **Trigger**     | TRIGGER04                                                               |
|-----------------|-------------------------------------------------------------------------|
| **Description** | ???            |

```sql
CREATE OR REPLACE FUNCTION question_search_update()
RETURNS TRIGGER
AS $$
  BEGIN
    IF (TG_OP = 'INSERT') THEN
      NEW.title_tsv = to_tsvector('english', NEW.title);
    ELSIF (TG_OP = 'UPDATE') THEN
      IF NEW.title <> OLD.title THEN
        NEW.title_tsv = to_tsvector('english', NEW.title);
      END IF;
    END IF;

    RETURN NEW;
  END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS question_search_update_trigger ON question CASCADE;
CREATE TRIGGER question_search_update_trigger
BEFORE INSERT OR UPDATE
ON question
FOR EACH ROW EXECUTE FUNCTION question_search_update();
```

| **Trigger**     | TRIGGER05                                                               |
|-----------------|-------------------------------------------------------------------------|
| **Description** | ???            |

```sql
CREATE OR REPLACE FUNCTION topic_search_update()
RETURNS TRIGGER
AS $$
  BEGIN
    IF (TG_OP = 'INSERT') THEN
      NEW.name_tsv = to_tsvector('english', NEW.name);
    ELSIF (TG_OP = 'UPDATE') THEN
      IF NEW.name <> OLD.name THEN
        NEW.name_tsv = to_tsvector('english', NEW.name);
      END IF;
    END IF;

    RETURN NEW;
  END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS topic_search_update_trigger ON topic CASCADE;
CREATE TRIGGER topic_search_update_trigger
BEFORE INSERT OR UPDATE
ON topic
FOR EACH ROW EXECUTE FUNCTION topic_search_update();
```

### 4. Transactions

> Transactions needed to assure the integrity of the data.

| SQL Reference       | Transaction Name                    |
|---------------------|-------------------------------------|
| Justification       | Justification for the transaction.  |
| Isolation level     | Isolation level of the transaction. |
| `Complete SQL Code` |                                     |


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> This code should also be included in the group's git repository and links added here.

### A.1. Database schema

### A.2. Database population

---

## Revision history

Changes made to the first submission:

None

---

GROUP2113, 18/04/2021

- Ana Inês Oliveira de Barros, up201806593@fe.up.pt
- João de Jesus Costa, up201806560@fe.up.pt
- João Lucas Silva Martins, up201806436@fe.up.pt
- Ricardo Jorge Cruz Fontão, up201806317@fe.up.pt (Editor)
