# Routes

## API Endpoints

## HTML
- GET => StaticPagesController#root -homepage

## API Endpoints

### users
- GET => /api/users/ -returns info for all users
- GET => /api/users/:id/ -returns info for a user
- POST => /api/users/ -sign up

### session
- POST => /api/session/ -log in
- DELETE => /api/session/ -log out

### teams
- GET => /api/teams -all teams a user is a part of
- GET => /api/teams/:id -certain team
- PATCH => /api/teams/:id -update team
- POST => /api/teams -create team
- DELETE => /api/teams/:id -delete team

### projects
- GET  => /api/:team_id/projects -gets all projects for a team
- POST => /api/:team_id/projects -creates project for a team
- PATCH => /api/:project_id -updates project
- DELETE => /api/:project_id/ -deletes a project

### columns
- GET  => /api/:project_id/columns/ -gets all columns on a project
- POST => /api/:project_id/columns/ -creates a column on a project
- PATCH => /api/:column_id/ -updates a column on a project
- DELETE => /api/:column_id/ -deletes a column on a project

### tasks
- GET => /api/:column_id/tasks -gets all the tasks for a column
- GET => /api/tasks/:id -gets a certain task (this will be a modal on projects page, so should it be nested more?)
- POST => /api/:column_id/tasks -create new task on a column
- PATCH => /api/:column_id/tasks/id -edit task on column

### tags
- POST => api/projects/:project_id/tags -create new tag
- DELETE => api/tags/:tag_id -update tag

## Front-end Routes

- '/' -homepage
- /#/:project_id -project page
- /#/:project_id/:task_id -task modal (both will be showing projects and tasks)
- /#/:user_id/my-teams -show page of all users teams (profile?)
- /#/user_id/my-tasks -my tasks page (or profile?)