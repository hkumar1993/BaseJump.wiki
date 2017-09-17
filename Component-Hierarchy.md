# React Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `LandingPage`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

### Landing Page
**NOTE:** Only displayed when no user is logged in
* LandingPage
  * LandingNavBar
  * LandingMain
  * LandingFooter

### Main App
**NOTE:** Only displayed when user is logged in
#### NavBar
* `NavBar`
  * `SessionButtonsContainer` + `SessionButtons`
    * State: `session`

#### Main
* `Main`
  * `Home`
    * State: `company` > `teams`, `projects`, `teamMembers`
    * State: `session` >`currentUser` > `todos`
  * `Projects`
    * `MessageBoard`
