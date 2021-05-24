# PA: Product and Presentation

Assembling a community-driven database of knowledge by asking and answering
questions.

## A9: Product

Many times, asking a question is the fastest path to get help with a problem,
and teaching is known to be an outstanding way to learn more about a topic. Our
product aggregates these qualities into a web service that grows over time and
promotes sharing knowledge. Users of our web site are able to ask questions from
a variety of themes and have the rest of the community answer them. This
knowledge exchange accumulates into a knowledge database available to every one.

### 1. Installation

The project is available as a docker image. To pull and run it, use the following
command:

```sh
docker run -it -p 8000:80 -e DB_DATABASE="postgres" -e DB_USERNAME="postgres" -e DB_PASSWORD="pg!lol!2021" lbaw2113/lbaw2113
```

### 2. Usage

[URL to the product](http://lbaw2113.lbaw-prod.fe.up.pt)

#### 2.1. Administration Credentials

Administration URL: http://lbaw2113.lbaw-prod.fe.up.pt/administration

| Username | Password |
| -------- | -------- |
| admin    | 123456   |

#### 2.2. User Credentials

| Type          | Username      | Password |
| ------------- | ------------- | -------- |
| basic account | bshakespeare3 | 123456   |
| moderator     | kobruen1      | 123456   |
| owner         | tjerrom0      | 123456   |

### 3. Application Help

> Describe where help has been implemented, pointing to working examples.

### 4. Input Validation

> Describe how input data was validated, and provide examples to scenarios using
> HTML validation and server-side validation.

### 5. Check Accessibility and Usability

> Provide the results of accessibility and usability tests using the following
> checklists. Include the results as PDF files in the group's repository. Add
> individual links to those files here.
>
> Accessibility: https://ux.sapo.pt/checklists/acessibilidade/  
> Usability: https://ux.sapo.pt/checklists/usabilidade/

### 6. HTML & CSS Validation

> Provide the results of the validation of the HTML and CSS code using the
> following tools. Include the results as PDF files in the group's repository.
> Add individual links to those files here.
>
> HTML: https://validator.w3.org/nu/  
> CSS: https://jigsaw.w3.org/css-validator/

### 7. Revisions to the Project

> Describe the revisions made to the project since the requirements
> specification stage.

### 8. Implementation Details

#### 8.1. Libraries Used

> Include reference to all the libraries and frameworks used in the product.  
> Include library name and reference, description of the use, and link to the
> example where it's used in the product.

#### 8.2 User Stories

> This subsection should include all high and medium priority user stories,
> sorted by order of implementation. Implementation should be sequential
> according to the order identified below.

| Id  | Name                                  |
| --- | ------------------------------------- |
| M01 | Authentication and individual profile |
| M02 | Posts                                 |
| M03 | Other user's profiles                 |
| M04 | Administration and static pages       |

> If there are new user stories, also include them in this table. The owner of
> the user story should have the name in **bold**. This table should be updated
> when a user story is completed and another one started.

| US Identifier | Name                           | Module | Priority   | Team Members                             | State |
| ------------- | ------------------------------ | ------ | ---------- | ---------------------------------------- | ----- |
| US01          | View questions                 | M02    | **high**   | **Ricardo Fontão**                       | 100%  |
| US02          | View other profiles            | M03    | **high**   | **Ana Barros**, Ricardo Fontão           | 100%  |
| US08          | View own profile               | M01    | **high**   | **Ana Barros**, Ricardo Fontão           | 100%  |
| US06          | Filter topics                  | M02    | **medium** | Ana Barros, **João Martins**             | 100%  |
| US07          | View users leaderboard         | M03    | **medium** | **Ana Barros**                           | 100%  |
| US09          | View questions leaderboard     | M02    | **medium** | **Ana Barros**                           | 100%  |
| US12          | Login                          | M01    | **high**   | **Ricardo Fontão**, João Costa           | 100%  |
| US11          | Register                       | M01    | **high**   | **Ricardo Fontão**, João Costa           | 100%  |
| US24          | Vote a question                | M02    | **high**   | **João Martins**                         | 100%  |
| US25          | Vote an answer                 | M02    | **high**   | **João Martins**                         | 100%  |
| US26          | Log out                        | M01    | **high**   | **Ricardo Fontão**                       | 100%  |
| US27          | Add comment                    | M02    | **medium** | **Ricardo Fontão**                       | 100%  |
| US29          | Edit own comments              | M02    | **medium** | **Ricardo Fontão**                       | 100%  |
| US04          | Filter question                | M02    | **high**   | **Ana Barros**, João Martins             | 100%  |
| US212         | Delete account                 | M01    | **medium** | João Costa, **João Martins**             | 100%  |
| US43          | Edit comments                  | M04    | **medium** | **Ricardo Fontão**                       | 100%  |
| US51          | View reported users            | M04    | **high**   | **João Martins**                         | 100%  |
| US53          | View topic proposals           | M04    | **medium** | **João Martins**                         | 100%  |
| US218         | Receive achievements           | M01    | **medium** | **Ricardo Fontão**                       | 100%  |
| US22          | Ask question                   | M02    | **high**   | **João Martins**                         | 100%  |
| US31          | Close question                 | M02    | **high**   | **João Martins**                         | 100%  |
| US210         | See notification               | M01    | **medium** | **Ricardo Fontão**                       | 100%  |
| US23          | Post answer                    | M02    | **high**   | **Ricardo Fontão**                       | 100%  |
| US03          | Question search                | M02    | **high**   | Ana Barros, **João Martins**, João Costa | 100%  |
| US010         | User search                    | M03    | **high**   | **Ana Barros**, João Martins             | 100%  |
| US213         | Receive reputation             | M01    | **medium** | **João Costa**                           | 100%  |
| US22          | Tag questions                  | M02    | **high**   | **João Costa**                           | 100%  |
| US011         | Topic search                   | M02    | **high**   | João Martins, **João Costa**             | 100%  |
| US21          | Edit profile                   | M01    | **high**   | **Ana Barros**, João Costa               | 100%  |
| US219         | Edit profile picture           | M01    | **medium** | Ana Barros, **João Costa**               | 100%  |
| US28          | Vote a comment                 | M02    | **medium** | **João Martins**                         | 100%  |
| US52          | Ban User                       | M04    | **high**   | **João Martins**                         | 100%  |
| US45          | Accept/Reject edit             | M04    | **medium** | **Ana Barros**                           | 100%  |
| US54          | Accept/decline topic proposals | M04    | **medium** | **Ana Barros**                           | 100%  |
| US46          | Close question                 | M04    | **medium** | **Ana Barros**                           | 100%  |
| US214         | Add bounty                     | M02    | **medium** | **João Martins**                         | 100%  |
| US05          | View topics                    | M02    | **medium** | João Martins, **João Costa**             | 100%  |
| US33          | Edit questions                 | M02    | **medium** | **Ricardo Fontão**                       | 100%  |
| US42          | Edit questions                 | M04    | **medium** | **Ricardo Fontão**                       | 100%  |
| US44          | Edit question tags             | M04    | **medium** | **João Martins**                         | 100%  |
| US211         | Submit topic proposal          | M02    | **medium** | **João Costa**                           | 100%    |
| US34          | Edit tags                      | M02    | **medium** | **João Costa**                           | 100%    |
| US13          | Password recovery              | M01    | **medium** | **Ricardo Fontão**                       | 0%    |
| US41          | Edit answers                   | M04    | **medium** | Ricardo Fontão, **Ana Barros**           | 0%    |
| US217         | Report user                    | M03    | **medium** | **Ana Barros**                           | 0%    |

---

## A10: Presentation

> This artefact corresponds to the presentation of the product.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).
>
> URL to the product: http://lbaw2113.lbaw-prod.fe.up.pt
>
> Slides used during the presentation should be added, as a PDF file, to the
> group's repository and linked to here.

### 2. Video presentation

> Screenshot of the video plus the link to the lbaw21gg.mp4 file

> - Upload the lbaw21gg.mp4 file to the video uploads'
>   [Google folder](https://drive.google.com/drive/folders/1HDNOZ4y834m7pXgJ0XjNa_ZC26e9-Xge?usp=sharing "Videos folder").
>   You need to use a Google U.Porto account to upload the video.
> - The video must not exceed 2 minutes.
> - Include a link to the video on the Google Drive folder.

---

## Revision history

- No changes were made since the first submission.

---

GROUP2113, 30/05/2021

- Ana Inês Oliveira de Barros, up201806593@fe.up.pt
- João de Jesus Costa, up201806560@fe.up.pt (Editor)
- João Lucas Silva Martins, up201806436@fe.up.pt
- Ricardo Jorge Cruz Fontão, up201806317@fe.up.pt

