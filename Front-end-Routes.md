# Front-end Routes
## `/login`
### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`
## `/signup`
### Sign up page
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `/`
This landing page shows what the website is about, as well as a navigation bar with login/signup or logout buttons. 
* `GET /`

## `/questions`
This page displays the ten most recent questions and their votes, as well as a navigation bar with login/signup or logout buttons. Each question has an edit and delete button if it belongs to the currently logged in user. Also, logged in users can vote the questions on this page. If the user uses the search bar then the questions displayed here will be relevant to the searched term.
* `GET /questions`

## `/questions/new`
This page displays a form with which a logged in user can craft a new question, as well as a navigation bar with login/signup or logout buttons.
* `GET /questions/new`
* `POST /questions/new`
## `/questions/:id`
This page displays individual questions with associated answers and votes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the questions, this page also displays an update and delete button. Logged in users can vote the questions and answers on this page, and can post answers. The logged in owners of those questions and answers can update or delete them.
* `GET /questions/:id`
* `DELETE /questions/:id`
* `POST /questions/:id/answers`
* `DELETE /questions/:id/answers`
* `PUT /questions/:id`
## `/logout`
This page displays two buttons, logout button and cancel button, if the current user is logged in. If the user is not logged in, they would be redirect to the login page. If the logged in user clicks on the logout button, it will end the session and redirect them to the home page('/'). If the logged in user clicks on the cancel button, the user would be redirect to the home page('/').
* `GET /logout`
