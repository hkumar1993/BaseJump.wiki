# Routes

## API Endpoints

### `users`
* `GET /api/users` - returns User information for login and to find team members of a project
* `POST /api/users` - create a new User
* `PATCH /api/users` - edit User

### `session`
* `POST /api/session` - Login a User
* `DELETE /api/session` - Logout a User

### `projects`
* `GET /api/projects` - return all Projects associated with current user
* `GET /api/projects/:id` - return specific project
* `POST /api/projects` - create new project
* `PATCH /api/projects/:id` - update project
* `DELETE /api/projects/:id` - delete project

#### Messages
#### `messages`
* `GET /api/projects/:id/messages` - return all messages associated with current project
* `GET /api/projects/:id/messages/:id` - return specific message
* `POST /api/projects/:id/messages` - create new message
* `PATCH /api/projects/:id/messages/:id` - update todolist
* `DELETE /api/projects/:id/messages/:id` - delete todolist


#### To-Dos
#### `todolists`
* `GET /api/projects/:id/todolists` - return all To-Do lists associated with current project
* `GET /api/projects/:id/todolists/:id` - return specific todolist
* `POST /api/projects/:id/todolists` - create new todolist
* `PATCH /api/projects/:id/todolists/:id` - update todolist
* `DELETE /api/projects/:id/todolists/:id` - delete todolist

#### `todos`
* `GET /api/projects/:id/todolists/:id/todos` - return all To-Do lists associated with current project
* `POST /api/projects/:id/todolists/:id/todos` - create new todo
* `GET /api/projects/:id/todos/:id` - return specific todo
* `PATCH /api/projects/:id/todos/:id` - update todo
* `DELETE /api/projects/:id/todos/:id` - delete todo

#### Schedule
#### `events`
* `GET /api/projects/:id/events` - return all events associated with current project
* `GET /api/projects/:id/events/:id` - return specific event
* `POST /api/projects/:id/events` - create new event
* `PATCH /api/projects/:id/events/:id` - update event
* `DELETE /api/projects/:id/events/:id` - delete event

#### Comments
#### `comments`
* `GET /api/projects/:id/comments?parent='type'&parentId='num'` - return all comments associated with parent of a certain type (`event`, `todolist`, `todo`, `message`) with id `num`
* `POST /api/projects/:id/comments?parent='type'&parentId='num'` - create new comment
* `DELETE /api/projects/:id/comments/:id` - delete comment

## Frontend Routes
* `/` - Main Landing Page
* `/signup` - Sign Up Page
* `/signin` - Sign in Page
* `/:userId/projects` - Main Projects View
* `:userId/projects/:projectId` - Project View
* `:userId/projects/:projectId/messages` - Project Message Board
* `:userId/projects/:projectId/messages/:messageId` - Message View
* `:userId/projects/:projectId/messages/new` - New Message
* `:userId/projects/:projectId/todolists` - Project Todo Lists
* `:userId/projects/:projectId/todolists/:listId` - Todo List View
* `:userId/projects/:projectId/todos/:todoId` - Todo View
* `:userId/projects/:projectId/schedule` - Project Schedule
* `:userId/projects/:projectId/events/:eventId` - Event View
* `:userId/projects/:projectId/events/new` - New Event
