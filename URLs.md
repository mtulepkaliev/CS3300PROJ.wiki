# URLS 
## URLS for viewing
### Task View Urls
- task_list/ (shows list of all tasks)
- task/<int:pk> (shows detailed view of the given task)
- task_list/department/<int:department_id> (shows all tasks part of the specified department)

### Department View URLS
- departments/ (shows list of all departments)
- departments/<int:pk>/ (shows detailed view of specified department)

### Student View URLs
- students/<int:pk>/ (shows detail view of the student)
- accounts/profile/ (automatically called by login, redirects to student detail view)

## URLS for CRUD
### Task CRUD URLs
- task/create (loads form to create new task)
- task/<int:pk>/update (loads form to update the given task)
- task/<int:pk>/delete  (loads confirmation screen to delete task)
- task/<int:pk>/toggle_complete (toggles the task's complete status)

### Department CRUD URLs
- departments/create (loads form to create new department)
- departments/<int:pk>/update (loads form to update the given department)
- departments/<int:pk>/delete  (loads confirmation screen to delete department)

### Student CRUD URLs
- students/register/ (Student registration page URL)
- students/update/<int:pk>/ (loads form to update the student's details)
- students/delete/<int:pk>/ (loads confirmation screen to delete student)
