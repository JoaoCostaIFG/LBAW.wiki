# PA: Product and Presentation

Assembling a community-driven database of knowledge by asking and answering
questions.

## A9: Product

This artefact describes the final product implementation of our project.

Many times, asking a question is the fastest path to get help with a problem,
and teaching is known to be an outstanding way to learn more about a topic. Our
product aggregates these qualities into a web service that grows over time and
promotes sharing knowledge. Users of our website can ask questions from a
variety of themes and have the rest of the community answer them. This knowledge
exchange accumulates into a knowledge database available to everyone.

The site will have a multi-criteria search tool, where users or guests (no
account needed) can find questions filtered by topics. Users will also be able
to answer, vote for answers/questions, earn or set bounties for a question and
create new topics through a moderated process. User participation and good
conduct will be rewarded through an “achievement“ system ranking the most active
and helpful users on top of the leaderboards.

### 1. Installation

The project is available as a docker image. To pull and run it, use the
following command:

```sh
docker run -it -p 8000:80 -e DB_DATABASE="postgres" -e DB_USERNAME="postgres" -e DB_PASSWORD="pg!lol!2021" lbaw2113/lbaw2113
```

### 2. Usage

- [URL to the product](http://lbaw2113.lbaw-prod.fe.up.pt)

- [URL to the source code](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113)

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

Throughout the website, we added help popovers that, on click, help the users
regarding features and information displayed on the current page.

Example of help popover:

![Help Popover](./static/help.png)

Example of a tooltip:

![Tooltip](./static/tooltip.png)

### 4. Input Validation

Laravel provides several different approaches to validate our application's
incoming data. From Laravel, we used both the validate method available on
incoming HTTP requests and the validation rules that provide the ability to
validate if values are unique in a given database table.

HTML form validation is a process of examining the HTML form page’s contents to
avoid errored-out data being sent to the server. This process is a significant
step in developing HTML-based web applications, as it can easily improve the
quality of the web page or the web application. There are two ways to perform
the HTML form Validation, and they are by Using HTML5 built-in functionality and
by Using JavaScript.

For HTML form validation, we used HTML5 built-in functionality by adding
validation attributes to form elements to specify various kinds of rules and
restrictions.

Examples of input validation:

The input requires a valid email.

![Email validation](./static/validation_example.png)

When registering an account, the password must pass the restrictions.

![Password validation](./static/validation_example2.png)

### 5. Check Accessibility and Usability

The following two files show the results of the checklists for the accessibility
and usability tests.

- [Accessibility](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/accessibility_report.pdf)
- [Usability](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/usability_report.pdf)

### 6. HTML & CSS Validation

#### HTML

The HTML was validated [here](https://validator.w3.org). The following reports
were produced:

- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_about.pdf)
  for the [about page](http://lbaw2113.lbaw-prod.fe.up.pt/about) - no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_ask.pdf)
  for the [ask question page](http://lbaw2113.lbaw-prod.fe.up.pt/ask) - no
  reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_admin.pdf)
  for the [admin page](http://lbaw2113.lbaw-prod.fe.up.pt/administration) - no
  reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_edit_question.pdf)
  for the
  [edit question page](http://lbaw2113.lbaw-prod.fe.up.pt/question/1/edit) - no
  reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_forgot_password.pdf)
  for the
  [forgot password page](http://lbaw2113.lbaw-prod.fe.up.pt/forgot-password) -
  no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_login.pdf)
  for the [login page](http://lbaw2113.lbaw-prod.fe.up.pt/login) - no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_propose_edit_answer.pdf)
  for the
  [propose answer edit page](http://lbaw2113.lbaw-prod.fe.up.pt/post/1/edit_proposal) -
  no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_propose_edit_question.pdf)
  for the
  [propose question edit page](http://lbaw2113.lbaw-prod.fe.up.pt/post/3/edit_proposal) -
  no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_question.pdf)
  for the
  [question page](http://lbaw2113.lbaw-prod.fe.up.pt/question/1/Does-Python-have-a-ternary-conditional-operator)
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_register.pdf)
  for the [register page](http://lbaw2113.lbaw-prod.fe.up.pt/register) - no
  reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_reset_password.pdf)
  for the reset password page (only accessible with a token
  [here](http://lbaw2113.lbaw-prod.fe.up.pt/reset-password)) - no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_home.pdf)
  for the [home page](http://lbaw2113.lbaw-prod.fe.up.pt) - no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_leaderboard.pdf)
  for the [leaderboard page](http://lbaw2113.lbaw-prod.fe.up.pt/leaderboard) -
  no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_news.pdf)
  for the [news page](http://lbaw2113.lbaw-prod.fe.up.pt/news) - no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_profile.pdf)
  for the [profile page](http://lbaw2113.lbaw-prod.fe.up.pt/profile/glehrian8) -
  no reports.
- [report](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/html_report_search.pdf)
  for the [search page](http://lbaw2113.lbaw-prod.fe.up.pt/search) - 3 reports.

On the search page, there was an error reported. We believe this error is a
mistake, because we followed the example
[here](https://www.w3.org/TR/xhtml-role/). On this page, there were also two
warnings. These warnings are part of [Bootstrap's](https://getbootstrap.com/)
internal code, so we can't do anything about it.

#### CSS

The CSS was validated [here](https://jigsaw.w3.org/css-validator/). The report
for the `style.css` file can be found
[here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2113/-/blob/master/doc/css_validator.pdf).

The errors reported are caused by the inability of the validator to use
CSS's`calc`, and not knowing about the Firefox specific `scrollbar-width`
property.

The warnings reported are, once again, caused by a lack of feature support by
the validator. It warns against the use of properties defined for compatibility
reasons and CSS variables.

### 7. Revisions to the Project

- Divided US02-View profile into two user stories: US02-View other's profiles
  and US08-View own profile;
- Added US219-Edit profile picture;
- Added US13-Password recovery;
- Added US14-View news;
- Divided US07-View leaderboard into two user stories: US07-View users
  leaderboard and US09-View questions leaderboard;
- Divided US03-Search into two stories: US03-Question search, US010-User search
  and US011-Topic search;
- Updated US priority from low to medium: US214, US217, US218;
- Restored 'NOT NULL' constraints to username and email of each user;
- Added 'isdeleted' boolean to users to signify deletion;
- Updated 'remove_user' rule;
- Fixed bug on reputation based on the user's posts' scores;
- Achievements are now considered when calculating a user's reputation;
- Added accepting answer trigger (updates reputation based on bounty);
- Changed adding an answer to subtract bounty from user's reputation;
- Changed all dates to timestamps to track time more accurately;
- Added condition to achievement trigger so that on reaching 100 reputation
  points a user becomes a moderator;
- Added on delete cascade to comment table to account for answer deletion;
- Added trigger to delete the post when a comment, answer or question are
  deleted;
- Added trigger to delete answer when an answer_question is deleted;
- Added trigger to delete notifications when a notification_post or
  notification_achievement is deleted;
- Added password_reset table for laravel reset password function and
  remember_token field to user table;
- Removed date from ban_user procedure.

### 8. Implementation Details

#### 8.1. Libraries Used

- [Remarkable](https://github.com/jonschlinkert/remarkable) - used to render
  markdown in questions and answers. Example
  [here](http://lbaw2113.lbaw-prod.fe.up.pt/question/1/Does-Python-have-a-ternary-conditional-operator).
- [StackEdit](https://benweet.github.io/stackedit.js) - editor used to insert
  questions in the website. Example
  [here](http://lbaw2113.lbaw-prod.fe.up.pt/ask).

#### 8.2 User Stories

| Id  | Name                                  |
| --- | ------------------------------------- |
| M01 | Authentication and individual profile |
| M02 | Posts                                 |
| M03 | Other user's profiles                 |
| M04 | Administration and static pages       |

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
| US32          | Tag questions                  | M02    | **high**   | **João Costa**                           | 100%  |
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
| US211         | Submit topic proposal          | M02    | **medium** | **João Costa**                           | 100%  |
| US34          | Edit tags                      | M02    | **medium** | **João Costa**                           | 100%  |
| US13          | Password recovery              | M01    | **medium** | **Ricardo Fontão**                       | 100%  |
| US41          | Edit answers                   | M04    | **medium** | Ricardo Fontão, **Ana Barros**           | 100%  |
| US217         | Report user                    | M03    | **medium** | **Ana Barros**                           | 100%  |

### 9. Implementation Problems

- Missing argument in leaderboard user cards leads to missing profile pictures
  in user leaderboard.
- When reporting users, the reason is missing on the administration page. This
  is caused by not passing the reason form input to the report creation, thus
  setting it as empty (default value).
- When searching for/clicking a tag, the page shows an exception. This is caused
  by a missing variable with no importance (the variable needs to be made
  optional).

---

## A10: Presentation

This artefact holds the information about and materials used on the final
presentation of the product. These materials include the presentation's slides
and a demonstration video.

### 1. Product presentation

Our product is a web app that allows users to ask and answer others' questions
with support for rich text editing. The app focuses on questions about computer
science and engineering and provides its users with the tools needed to share
and acquire new knowledge. It is also important for us that all this information
is available freely to anyone that needs it, so in order to read the contents of
our website, an account isn't needed.

We strive for an open platform of knowledge and collaboration. Searching for the
information you need is easy and quick. Our users are incentivized to share what
they know by an achievement and reputation system. Users can spend their
acquired reputation to place bounties on the questions that they want to get
answered the fastest. The user that has the accepted answer on a bountied
question, receives the bounty as a bonus reputation. The users that have the
highest reputations are presented on the leaderboard.

URL to the product: [lbaw2113](http://lbaw2113.lbaw-prod.fe.up.pt/)

### 2. Video presentation

![video screenshot](./static/lbaw2113_screenshot.jpg)

[Product presentation video](https://drive.google.com/file/d/1_yqHPNZzwUB0-LXgl_Qdpih-4f66Qx28/view?usp=sharing)

---

## Revision history

- No changes were made since the first submission.

---

GROUP2113, 30/05/2021

- Ana Inês Oliveira de Barros, up201806593@fe.up.pt
- João de Jesus Costa, up201806560@fe.up.pt (Editor)
- João Lucas Silva Martins, up201806436@fe.up.pt
- Ricardo Jorge Cruz Fontão, up201806317@fe.up.pt

