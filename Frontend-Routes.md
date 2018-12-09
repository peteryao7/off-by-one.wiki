# Component Structure
* <code>Root</code>
  * <code>App</code>
    * <code>NavBar</code>
    * (main component)
    * <code>Footer</code>

# Routes defined in App
* <code>/</code> - Homepage
  * <code>Splash</code>
* <code>/login</code> - Log in page
  * <code>SessionForm</code>
* <code>/signup</code> - Sign up page
  * <code>SessionForm</code>
* <code>/users/:userId</code> - Your profile page
  * <code>UserShow</code>
* <code>/users</code> - Shows all registered users
  * <code>UsersIndex</code>
* <code>/questions/:questionId</code> - Show question and all its answers
  * <code>QuestionShow</code>
* <code>/questions/:questionId/edit</code> - Edit your question
  * <code>QuestionForm</code>
* <code>/questions/form</code> - Ask a question
  * <code>QuestionForm</code>
* <code>/questions/:questionId/:answerId</code> - Answer a question
  * <code>AnswerForm</code>
* <code>/questions/:questionId/:answerId/edit</code> - Edit your answer
  * <code>AnswerForm</code>