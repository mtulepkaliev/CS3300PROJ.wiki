# URLS 
## URLS for viewing
- task_list (shows list of all tasks)
- task/<int:pk> (shows detailed view of the given task)

## URLS for CRUD
- task/create (loads form to create new task)
- task/<int:pk>/update (loads form to update the given task)
- task/<int:pk>/delete  (loads confirmation screen to delete task)
- task/<int:pk>/toggle_complete (toggles the task's complete status)