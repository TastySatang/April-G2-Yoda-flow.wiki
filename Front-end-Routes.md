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
This page displays the questions and their answers with all the votes that they have, as well as a navigation bar with login/signup or logout buttons. Each question has an edit and delete button if it belongs to the currently logged in user. Also, logged in users vote the questions and answers on this page.
* `GET /`
* `POST /answers/:id/votes`
* `DELETE /answers/:id/votes`
* `POST /questions/:id/votes`
* `DELETE /questions/:id/votes`