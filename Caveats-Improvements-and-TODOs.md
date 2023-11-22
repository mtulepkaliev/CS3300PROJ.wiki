# Improvements
Here is a list of things that could have been done better or implemented more efficiently.
## Combination of student and user objects
The student and user objects could have been combined into a single object that extends the django user object.
This would have allowed for a more seamless integration with the django authentication system and would have allowed for the use of the django admin page to manage students, as well as fixing isuees with users that do not have a corresponding student object.

This was not implemented due to the basis for the code being the in class tutorial, which used a separate student object.

## Making use of django default permissions
Django has a built in permissions system that allows for permissions to be granted to users and groups for specific models.

Although no object level permisisons are provided, they are not always needed; For example when it comes to the admin user it would be more efficient to use the built in permissions system to grant the admin user all permissions rather than granting them all permissions for each object.

## Not using generic django views
Generic views were used as the basis of all detail and list views for the project. While handy, the default context implemented could esily be replicated and the somewhat obscured nature of the generic views made it difficult to implement custom functionality. In the department list view, the department list was being passed to the template but some of the fields were not accesible for reasons unknown. Furthermore reassigning deaprtment_list in get_context_data caused the same issue but adding the queryset to the context dictionary under a different name worked fine. This is why the department list view has a custom get_context_data function. 

# TODOs
Here is a list of things that could be done to improve the project.
## Allow assignemnt of deaprmtent leadership and admin status throught user page
Currently the only way to make someone a departmenty leader or admin is through the django admin page.
It would be nice to be able to do this though the edit student page.
This would require seperate forms that are loaded depending on the user's permissions.

## Higher code coverage
The code coverage for the project is currently at 74%.
Could be worse but could be better, ideally closer to 100%; 90% would be a good goal.