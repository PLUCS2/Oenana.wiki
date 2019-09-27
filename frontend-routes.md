Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)


The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /users/:user_id
  * ProfileComponent
  * TaskIndex(filtered for user)
  * ProjectIndex(filtered for user)
* /project/:project_id
  * ProjectShow
  * TaskIndex(filtered by project)
* /task/:task_id
  * TaskShow
* /team/:team_id
  * TeamShow
  * TeamMemberIndex

