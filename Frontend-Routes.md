Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)


The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
  * `TaskIndex(filtered for user)`
  * `ProjectIndex(filtered for user)`
* `/project/:projectId`
  * `ProjectShow`
  * `TaskIndex(filtered by project)`
* `/task/:taskId`
  * `TaskShow`
* `/team/:teamId`
  * `TeamShow`
  * `TeamMemberIndex`
* `/team/new`
  * `TeamCreate`
* `/task/new`
  * `TaskCreate`
* `/project/new`
  * `ProjectCreate`
* `/projects/:projectId/edit`
  * `ProjectEdit`
* `/tasks/:taskId/edit`
  * `TaskEdit`
