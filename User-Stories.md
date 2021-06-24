# User Story 1: Login
As an **unauthorized user,* I want to be able to **login to the website via a form**, so that **I can access my private information.**

## Questions for Developing Acceptance Criteria
* Will the user enter a username or an email address to login?
  * User will login via email and password
* What routes should we use for login?
  * User will login via /login route
* Where should the user be redirected after login?
  * User will be redirected to the / homepage
* Will we allow OAuth authentication via a third party?
  * Not yet -- maybe in a future story
* What happens if the user doesn't exist yet?
  * Display the message Invalid Login :( please try again.
* What happens if the user enters the wrong password?
  * Display the message Invalid Login :( please try again.
* Should this story include allowing a user to reset their password?
  * Not yet -- maybe in a future story
* Should logging in use session-based or use token-based authentication?
  * We will use token-based auth for now

## Acceptance criteria
1. Given that I'm a logged-out user and
  * When I'm on the /login route
  * Then there will be a login form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message Invalid Login :( please try again.
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  * Then at the top of the form, I will see a red message Invalid Login :( please try again.
4. When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
  * Then I will be redirected to the homepage at the / route.
5. Given that I am a logged-in user
  * When I refresh the homepage at the / route
  * Then I will still be logged in
6. Given that I am a logged-out user
  * When I try to navigate to the homepage at the / route
  * Then I will be redirected to the /login route

# User Story 2: Sign Up
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access this awesome website.

## Questions for Developing Acceptance Criteria
* How long should the user session last?
* What information are we collecting from the user?
* What does the UX like? What does the form look like? How simple is it?
* Where should the user be redirected after signup?
* What happens if the user has signed up previously? (what makes a user unique?)
* What are the password requirements?
* What happens if the user's password isn't strong enough?
* Are we allowing sign up via OAuth?
* Do we need a confirmation email?
* What routes should we use for sign up?

# User Story 3: Questions
As an authorized user, I should be able to ask a question to the website about Star Wars. Other users can then answer my question. When I click "ask a question" a form should appear for me to fill out, then I can post that form's information to the database which then appears on the website.

# User Story 4: Answers
As an authorized user, I should be able to answer someone else's question about Star Wars. When I click "answer" on another users question, a form should appear for me to fill out, then I can post that form to the database which then appears on the website below a question as an answer.

# User Story 5: Votes
As an authorized user, I should be able to upvote a question or answer I think is good. If I think a question or answer belongs in the sarlacc pit, I can downvote it. The amount of votes a question or answer has should appear to the side of the question or answer.