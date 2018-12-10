## HTML
* <code>GET / StaticPagesController#root</code>

## API Endpoints

### <code>users</code>
* <code>GET /api/users</code> - returns the user's information of questions and answers
* <code>POST /api/users</code> - sign up
* <code>PATCH /api/users/:id</code> - edit current user's information

### <code>session</code>
* <code>POST/api/session</code> - log in
* <code>DELETE/api/session</code> - log out

### <code>questions</code>
* <code>GET /api/questions</code></code> - return all questions
* <code>GET /api/questions/:question_id</code> - return a question
* <code>POST /api/questions</code> - create a question
* <code>PATCH /api/questions/:question_id</code> - edit a question
* <code>DELETE /api/questions/:question_id</code> - delete a question

## <code>answers</code>
* <code>GET /api/questions/:question_id/answers</code> - returns answers to the question
* <code>POST /api/questions/:question_id</code> - create an answer to the question
* <code>PATCH /api/questions/:question_id/:answer_id</code> - edit answer to the question
* <code>DELETE /api/questions/:question_id/:answer_id</code> - delete answer to the question