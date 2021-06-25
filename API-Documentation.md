# API Documentation

# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Votes
* A logged in user can upvote or downvote a question or answer with visible confirmation without causing a refresh/redirect.

   * `POST /api/questions/:id/votes/`
   * `POST /api/answers/:id/votes`
   * `DELETE /api/questions/:id/votes/:id`
   * `DELETE /api/answers/:id/votes/:id`
   * `PUT /api/answers/:id/votes/:id`
   * `PUT /api/questions/:id/votes/:id`
