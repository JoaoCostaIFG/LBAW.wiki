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

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.  
> Relation schemas are specified in the compact notation:  

| Relation reference | Relation Compact Notation                                                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R01                | Users(__id__, name **NN**, username **UK NN**, password **NN**, email **UK NN**, about, picture, reputation **NN DF** 0)                                           |
| R02                | Bans(__idUser__ -> Users, __idAdmin__ -> Administrators, date **NN DF** Today, reason)                                                                                   |
| R03                | Moderators(__idUser__ -> Users)                                                                                                                                     |
| R04                | Administrators(__idModerator__ -> Moderators)                                                                                                                       |
| R05                | News(__id__, idAdmin->Administrators, title **NN**, body, date **NN DF** Today)                                                                                                          |
| R06                | TopicProposals(__id__, idUser->Users, idAdmin->Administrators, topicName **NN**, date **NN DF** Today, reason, accepted **NN DD** 0 **CK** accepted=1 OR accepted=0) |
| R07                | Achievements(__id__, title **NN UK**, body **NN**)                                                                                                                    |
| R08                | Achieved(__idUser__ -> Users, __idAchievement__ -> Achievements, date **NN DF** Today)                                                                              |
| R09                | Posts(__id__, idOwner->Users, body **NN**, /score **NN DF** 0, date **DF** Today)                                                                                   |
| R10                | Votes(__idPost__->Posts, __idUser__->Users, value **CK** value=1 OR value=-1)                                                                                        |
| R11                | EditProposals(__id__, idPost->Posts **NN**, idUser->Users **NN**, idModerator->Moderators, body **NN**, accepted **NN DF** 0 **CK** accepted=1 OR accepted=0)         |
| R12                | Answers(__idPost__ -> Posts, idQuestion->Questions)             |
| R13                | Comments(__idPost__ -> Posts, idQuestion->Questions, idAnswer->Answers **CK** (idQuestion=NULL and idAnswer!=NULL) or (idAnswer=NULL and idQuestion!=NULL)                                                                                                                 |
| R14                | Questions(__idPost__ -> Posts, acceptedAnswer->Answers, title **UK NN**, bounty **NN CK** bounty>=0 AND bounty <= 500, closed **NN CK** closed=1 OR closed=0            |
| R15                | Topics(__id__, name **NN UK**)                                                                                                                                        |
| R16                | TopicQuestions(__idTopic__->Topics, __idQuestion__->Questions)                                                                                                       |
| R17                | Reports(__idPost__->Posts, __idUser__->Users, date **NN DF** Today, reason)                                                                                          |
| R18                | Notifications(__id__, date **NN DF** Today, text, idUser->Users)                                                                                                            |
| R19                | NotificationAchievements(__idNotification__->Notifications, idAchievement->Achievements)                                                                             |
| R20                | NotificationPosts(__idNotification__->Notifications, idPost->Posts)                                                                                                  |

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name | Domain Specification           |
|-------------|--------------------------------|
| Today       | DATE DEFAULT CURRENT_DATE      |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**                | User                                                     |
|------------------------------|----------------------------------------------------------|
| **Keys**                     | { id }, { email }, { username }                          |
| **Functional Dependencies:** |                                                          |
| FD0101                       | id → {email, name, password, about, picture, reputation} |
| FD0102                       | email → {id}                                             |
| FD0103                       | username → {id}                                          |
| **NORMAL FORM**              | BCNF                                                     |


| **TABLE R02**                | Ban                              |
|------------------------------|----------------------------------|
| **Keys**                     | { idUser }                       |
| **Functional Dependencies:** |                                  |
| FD0201                       | idUser → {idAdmin, date, reason} |
| **NORMAL FORM**              | BCNF                             |


| **TABLE R03**                | Moderator  |
|------------------------------|------------|
| **Keys**                     | { idUser } |
| **Functional Dependencies:** |    ---     |
| **NORMAL FORM**              | BCNF       |


| **TABLE R04**                | Administrator   |
|------------------------------|-----------------|
| **Keys**                     | { idModerator } |
| **Functional Dependencies:** |                 |
| **NORMAL FORM**              | BCNF            |


| **TABLE R05**                | News                        |
|------------------------------|-----------------------------|
| **Keys**                     | { id }                      |
| **Functional Dependencies:** |                             |
| FD0501                       | id → {idAdmin, title, body} |
| **NORMAL FORM**              | BCNF                        |


| **TABLE R06**                | TopicProposal                                             |
|------------------------------|-----------------------------------------------------------|
| **Keys**                     | { id }                                                    |
| **Functional Dependencies:** |                                                           |
| FD0601                       | id → {idUser, idAdmin, topicName, date, reason, accepted} |
| **NORMAL FORM**              | BCNF                                                      |


| **TABLE R07**                | Achievement        |
|------------------------------|--------------------|
| **Keys**                     | { id }             |
| **Functional Dependencies:** |                    |
| FD0701                       | id → {title, body} |
| FD0702                       | title → {id}       |
| **NORMAL FORM**              | BCNF               |


| **TABLE R08**                | Achieved                        |
|------------------------------|--------------------------------|
| **Keys**                     | { {idUser, idAchievement} }    |
| **Functional Dependencies:** |                                |
| FD0801                       | idUser, idAchievement → {date} |
| **NORMAL FORM**              | BCNF                           |


| **TABLE R09**                | Post                              |
|------------------------------|-----------------------------------|
| **Keys**                     | { id }                            |
| **Functional Dependencies:** |                                   |
| FD0901                       | id → {idOwner, body, score, date} |
| **NORMAL FORM**              | BCNF                              |


| **TABLE R10**                | Vote                     |
|------------------------------|--------------------------|
| **Keys**                     | { {idPost, idUser} }     | 
| **Functional Dependencies:** |                          |
| FD1001                       | idPost, idUser → {value} |
| **NORMAL FORM**              | BCNF                     |


| **TABLE R11**                | EditProposal                                           |
|------------------------------|--------------------------------------------------------|
| **Keys**                     | { id }                                                 | 
| **Functional Dependencies:** |                                                        |
| FD1101                       | id → {idPost, idUser, idModerator, body, accepted}     |
| **NORMAL FORM**              | BCNF                                                   |


| **TABLE R12**                | Answer                |
|------------------------------|-----------------------|
| **Keys**                     | { idPost }            | 
| **Functional Dependencies:** |                       |
| FD1201                       | idPost → {idQuestion} |
| **NORMAL FORM**              | BCNF                  |


| **TABLE R13**                | Comment                         |
|------------------------------|---------------------------------|
| **Keys**                     | { idPost }                      | 
| **Functional Dependencies:** |                                 |
| FD1301                       | idPost → {idQuestion, idAnswer} |
| **NORMAL FORM**              | BCNF                            |


| **TABLE R14**                | Question                                         |
|------------------------------|--------------------------------------------------|
| **Keys**                     | { idPost }                                       | 
| **Functional Dependencies:** |                                                  |
| FD1401                       | idPost → {acceptedAnswer, title, bounty, closed} |
| FD1402                       | title → {idPost}                                 |
| FD1403                       | acceptedAnswer → {idPost}                        |
| **NORMAL FORM**              | 2NF                                              |


| **TABLE R15**                | Topic       |
|------------------------------|-------------|
| **Keys**                     | { id, name }| 
| **Functional Dependencies:** |             |
| FD1501                       | id → {name} |
| FD1502                       | name → {id} |
| **NORMAL FORM**              | BCNF        |


| **TABLE R16**                | TopicQuestion             |
|------------------------------|---------------------------|
| **Keys**                     | { {idTopic, idQuestion} } | 
| **Functional Dependencies:** |           ---             |
| **NORMAL FORM**              | BCNF                      |


| **TABLE R17**                | Report                          |
|------------------------------|---------------------------------|
| **Keys**                     | { {idPost, idUser} }            | 
| **Functional Dependencies:** |                                 | 
| FD1701                       | idPost, idUser → {date, reason} |
| **NORMAL FORM**              | BCNF                            |


| **TABLE R18**                | Notification              |
|------------------------------|---------------------------|
| **Keys**                     | { id }                    | 
| **Functional Dependencies:** |                           | 
| FD1801                       | id → {date, text, idUser} |
| **NORMAL FORM**              | BCNF                      |


| **TABLE R19**                | NotificationAchievement          |
|------------------------------|----------------------------------|
| **Keys**                     | { idNotification }               | 
| **Functional Dependencies:** |                                  | 
| FD1901                       | idNotification → {idAchievement} |
| **NORMAL FORM**              | BCNF                             |
 

| **TABLE R20**                | NotificationPost          |
|------------------------------|---------------------------|
| **Keys**                     | { idNotification }        | 
| **Functional Dependencies:** |                           | 
| FD2001                       | idNotification → {idPost} |
| **NORMAL FORM**              | BCNF                      |

> If necessary, description of the changes necessary to convert the schema to BCNF.  
> Justification of the BCNF.  

**Justification of the BCNF:**

### 4. SQL Code

> SQL code necessary to build (and rebuild) the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.  

```sql
DROP TABLE IF EXISTS Users;
CREATE TABLE Users (
    id INTEGER PRIMARY KEY,
    name text NOT NULL,
    username text NOT NULL UNIQUE,
    password text NOT NULL,
    email text NOT NULL UNIQUE,
    about text,
    picture text,
    reputation INTEGER NOT NULL DEFAULT 0
);

DROP TABLE IF EXISTS Bans;
CREATE TABLE Bans (
    idUser INTEGER,
    idAdmin INTEGER,
    date timestamp NOT NULL DEFAULT Today,
    reason text,
    PRIMARY KEY (idUser, idAdmin),
    FOREIGN KEY(idUser)
        REFERENCES Users(id),
    FOREIGN KEY(idAdmin)
        REFERENCES Administrators(id),
);

DROP TABLE IF EXISTS Moderators;
CREATE TABLE Moderators (
    idUser INTEGER PRIMARY KEY,
    FOREIGN KEY(idUser)
        REFERENCES Users(id),
);

DROP TABLE IF EXISTS Administrators;
CREATE TABLE Administrators (
    idModerator INTEGER PRIMARY KEY,
    FOREIGN KEY(idModerator)
        REFERENCES Moderators(idUser),
);

DROP TABLE IF EXISTS News;
CREATE TABLE News (
    id INTEGER PRIMARY KEY,
    idAdmin INTEGER,
    title text NOT NULL,
    body text,
    date timestamp NOT NULL DEFAULT Today,
    FOREIGN KEY(idAdmin)
        REFERENCES Administrators(idModerator),
);
```

---


## A6: Indexes, triggers, user functions, transactions and population

> Brief presentation of the artefact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load), organized in subsections.  
 
#### 1.1. Tuple Estimation
 
> Estimate of tuples at each relation.  

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | Table1        | units|dozens|hundreds|etc | order per time |
| R02                | Table2        | units|dozens|hundreds|etc | dozens per month |
| R03                | Table3        | units|dozens|hundreds|etc | hundreds per day |
| R04                | Table4        | units|dozens|hundreds|etc | no growth |

#### 1.2. Frequent Queries
 
> Most important queries (SELECT) and their frequency.  

| **Query**       | SELECT01                               |
|-----------------|----------------------------------------|
| **Description** | One sentence describing the query goal |
| **Frequency**   | magnitude per time                     |
| `SQL code`      |                                        |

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

***
GROUP2113, 18/04/2021
 
- Ana Inês Oliveira de Barros, up201806593@fe.up.pt 
- João de Jesus Costa, up201806560@fe.up.pt 
- João Lucas Silva Martins, up201806436@fe.up.pt
- Ricardo Jorge Cruz Fontão, up201806317@fe.up.pt (Editor)