### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
     * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
###Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can click on the logout button and be redirected to the log out page `/logout`.
      * On the `/logout` page I can click on the logout button
        * So that I can easily log out to keep my information secure.
      * I can also click on the cancel button and be redirected to the home `/` page

# User Story 3: Questions
### Create questions
* As a logged in user, I want to be able to post new 
  * When I'm on the /questions page:
    * I can write and submit questions.
      * so that I can be the best Star Wars trivia player.
### Viewing questions
* As a logged in or logged out user, I want to be able to view a selection of the most recent questions.
  * When I'm on the `/` page: 
    * I can view the ten most recently posted questions
      * So that I can browse the current Star Wars trivia
* As a logged in or logged out user, I want to be able to view a specific questions.
  * When I'm on the `/` page:
    * I can search for questions that has already been asked
      * So that I don't have to ask and wait for others to answer my Star Wars question.
### Updating Questions	
* As a logged in user, I want to be able to edit my questions by clicking an Edit button associated with the question anywhere that question appears.
  * When I'm on the /questions, /questions/:id, or /users/:id/questions pages:
     *I can click "Edit" to make permanent changes to the question I have posted.
  *  So that I can fix any errors I make in my questions.
### Deleting Questions
* As a logged in user, I want to be able to delete my questions by clicking a Delete button associated with the question anywhere that question appears.
  * When I'm on the /questions, /questions/:id, or /users/:id/questions pages:
    * I can click "Delete" to permanently delete a question I have posted.
       * So that when I realize I shouldn't have publicly said something, I can easily remove it.

As an authorized user, I should be able to ask a question to the website about Star Wars. Other users can then answer my question. When I click "ask a question" a form should appear for me to fill out, then I can post that form's information to the database which then appears on the website.

# User Story 4: Answers
### Create an Answer
* As a logged in user, I want to be able to post new answer to an already posted question.
  * When I'm on the /questions/:id page:
    * I will have a form to submit an answer for that pages question
      * So that I can share my answers with my friends.
### Viewing Answers
* As a logged in or logged out user, I want to be able to view all the answers of a given question.
  * When I'm on the /questions:/id page:
    * I can view all of the answers to that question and associated up/down votes.
      * So that I can read and get help with that question.
### Updating Answers
* As a logged in user, I want to be able to edit my answers by clicking an Edit button associated with the answer anywhere that answer appears.
  * When I'm on the /questions/:id or /users/:id/answers /:id, pages: 
    * I can click "Edit" to make permanent changes to the answer I have posted.
      * So that I can fix any errors I make in my answer.
### Deleting Answers
* As a logged in user, I want to be able to delete my answer by clicking a Delete button associated with the answer anywhere that answer appears.
  * When I'm on the /questions/:id or /users/:id/answers /:id, pages:
    * I can click "Delete" to permanently delete an answer I have posted.
     * So that when I realize I shouldn't have publicly said something, I can easily remove it.

As an authorized user, I should be able to answer someone else's question about Star Wars. When I click "answer" on another users question, a form should appear for me to fill out, then I can post that form to the database which then appears on the website below a question as an answer.

# User Story 5: Votes

### Upvoting Question or Answer
* As an authorized user, I should be able to upvote a question or answer I think is good and it will highlight the upvote button. 
  * My upvote is created in the database.
	 
### Downvoting Question or Answer
* If I think a question or answer belongs in the sarlacc pit, I can downvote it and it will highlight the downvote button. 
  * My downvote is created in the database.
### Reading Votes
* The amount of votes a question or answer has should appear to the side of the question or answer.

### Updating Voting
* If I click a different kind of vote, my vote type is switched to that kind of vote on the page and is updated in the database to reflect that. 

### Deleting Votes
* If I click my upvote or downvote again it will unhighlight it and delete it from the database.

As an authorized user, I should be able to upvote a question or answer I think is good. If I think a question or answer belongs in the sarlacc pit, I can downvote it. The amount of votes a question or answer has should appear to the side of the question or answer.