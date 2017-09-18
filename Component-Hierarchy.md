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
* `LandingPage`
  * `LandingNavBar`
  * `LandingMain`
    * `SessionForm`
    * `AccountSetupForm`

### Main App
**NOTE:** Only displayed when user is logged in
#### NavBar
* `NavBar`

#### Main
* `Main`
  * `HomeViewContainer`
    * State: `projects`
    * State: `session` >`currentUser` > `todos`
      * `HomeView`
  * `ProjectItemContainer`
    * `ProjectItemIndex` / `ProjectItem`

### ProjectViews
* `ProjectContainer`
  * State : `project`
    * `Project`
  * State : `tools`
    * 'toolItems'

### Message Board
* `MessageContainer`
  * State : `messages`, `comments`
    * `MessageIndex`
    * `MessageItems`

#### Message View
* `Message`
  * `CommentsContainer`
    * `CommentItems`

#### New Message
* `NewMessageForm`

### To-Dos
* `TodosContainer`
  * State : `messages`, `comments`
    * `TodoListIndex`
    * `TodoListItem`
    * `TodoItemContainer`
    * `TodoItem`

#### New TodoList / Todo
* `TodoForm`

#### TodoList View
* `TodoList`
  * `TodoItemContainer`
    * `TodoItem`
  * `CommentsContainer`
    * `CommentItems`

#### Todo View
* `TodoItem`
* `CommentsContainer`
  * `CommentItems`

### Schedule
* `EventsContainer`
  * State: `events`
  * `EventsIndex`
    * `EventItem`

#### EventView
* `EventItem`
* `CommentsContainer`
  * `CommentItems`

#### New Event
* `EventsForm`
