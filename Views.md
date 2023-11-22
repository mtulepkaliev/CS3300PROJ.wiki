# Views
- index (loads home page)
## Task Views
- taskListView
    - generic list view
    - get_queryset is overridden to sort by completeness, deadline, and priority as well as filter by department if the argument is provided
- taskDetailView
   - generic detail view
   - sends can_edit bool to template through context to determine if edit and delete buttons should be displayed
- taskCreateView
   - requires user to be logged in to create task
   - if POST request then creates task with form
   - if GET request renders task form
- taskUpdateView
    - Requires user to be logged in and have the manage_task permission, throws error message if not
    - identical to create view but form instance is existing task
- taskDeleteView
    - Requires user to be logged in and have the manage_task permission, throws error message if not
    - if POST request then deletes specified task
    - if GET request then renders delete confirmation page
- taskToggleCompleteView
    - Requires user to be logged in and have the manage_task permission, does nothing if not
    - modifies task to negate complete bool and saves to DB
    - redirects to calling page for seamless transition

## Department Views
- departmentListView
    - generic list view
    - get_context_data is overridden to add a list of all departments to the context, because the default one for some reason does not make all data avaliable for reasons only god knows
    - adds boolean is_admin to context to determine if edit and delete buttons should be displayed
- departmentDetailView
    - generic detail view
    - sends member and leader lists to template through context
    - sends can_edit bool to template through context to determine if edit and delete buttons should be displayed
- departmentCreateView
    - Requires user to be logged in and have the manage_department permission, returns error http response if not
    - if POST request then creates department with form
    - if GET request renders department form
- departmentUpdateView
    - Requires user to be logged in and have the manage_department permission, returns error http response if not
    - identical to create view but form instance is existing department
- departmentDeleteView
    - Requires user to be logged in and have the manage_department permission, returns error http response if not
    - if POST request then deletes specified department
    - if GET request then renders delete confirmation page

## Student Views
- studentDetailView
    - generic detail view
    - sends can_edit bool to template through context to determine if edit and delete buttons should be displayed
    - sends membership list to template through context
- studentUpdateView
    - Requires user to be logged in and have the manage_student permission, returns error http response if not
- studentDeleteView
    - Requires user to be logged in and have the manage_student permission, returns error http response if not
    - if POST request then deletes specified student
    - if GET request then renders delete confirmation page

