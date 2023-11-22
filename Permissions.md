# Permissions for users

## list of permissions
- manage_task
- manage_department
- manage_student

## Permission groups
### admin group
Users that are part of the admin group are granted manage permissions for all objects

Additionally admin users are the only users who can create new departments

Admin users are the only users who can delete and edit user details, apart from the user themselves

### department leader group
Upon creation of a department, a group is created to represent the department leaders

Users that are part of this group are granted manage permissions for all tasks to which the department is assigned

Additionally, users that are part of this group are granted manage permissions for the department itself

### department member group

Upon creation of a department, a group is created to represent the department members

This group is not explicitly granted any permissions, but is used to determine which users are members of the department

### student group

Upon creation of a student, they are automatically added to the student group

This group serves no purpose as of now but may be used in the future to grant permissions to all students if users other than students are added to the system

## Object level permissions
Object level permissions were implemented using the django guardian package

This allows for permissions to be granted to specific users or groups for specific objects

### Creating object level permissions
Object level permissions are created by adding to a model's permissions tuple with the Meta class for the object

Each permission is a tuple of the form (permission_name,permission_description)

Example from task model:
```python
    class Meta:
        permissions = (
            ('manage_task','Manage task'),
        )
```

### Assigning object level permissions
Object level permissions are assigned int the django guardian package using the assign_perm function

assign_perm has the form assign_perm(permission_name,user_or_group,object_instance)

permissions are automatically assigned to objects upon creation and updating by overriding the save method for the object

Within the save method we can check if the object is being creted by checking if it has a primary key with 
```python
    if not self.pk:
        # object is being created
```

Object Level permissions are assigned to the obejcts in the following manner

### All objects
Upon the creation of a new object, the admin group is granted manage permissions for the object

### Task objects
The task model makes use of a custom helper function to update permissions named updatePermissions(departmentSet,studentSet), which makes sure only the users and departments that are assigned to the task have permissions for the task, it grants manage permission to departmetns and users who do not yet have it and removes permissions from departments and users who are no longer assigned to the task

In addition, if a deparmtent is added to the task, the department is added to all of the tasks child tasks; note user permissions are not inherited

### Department objects
Upon the creation of a new department, member and leader groups are created for the department

The leader group is granted manage permissions for the department

### Student objects
Upon the creation of a new student, the student is added to the student group

Manage student permissions are granted to the student's user and to the admin group

## Checking permissions
Permissions are checked in the views using the has_perm function from the django guardian package
which has the form has_perm(permission_name,object_instance) and returns a boolean

Anything that requires a user to be logged in is checked using the @login_required decorator packadged with django

Note that if you want to check permissions in a view that does not require a user to be logged in, you must check if the user is authenticated before checking permissions

Example:
```python 
if(self.request.user.is_authenticated and self.request.user.has_perm('permission_name',object_instance)):
    # user has permission
```

## Permissions and object deletion
The django guardian documentation references issues that may arise when deleting objects that have object level permissions

The object level permissions are not deleted, and are now "orpahned", an issue can arise if a new object is created with the same primary key as the deleted object, as the new object will inherit the old object's permissions

To avoid this issue, the delete method for each object is overridden to remove all object level permissions for the object before deleting it


