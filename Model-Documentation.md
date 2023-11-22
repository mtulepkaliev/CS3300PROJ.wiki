# Task
## Model Fields
- summary : 200 char CharField
- detail : 1000 char TextField
- is_complete : boolean field
- date_created : DateTimeField (auto populates with current time on instance creation)
- deadline: DateTimeField (Nullable)
- priority : IntegerField (Choices 1,2,3 correspond to High,Medium,Low priority)
- parent_task : ForeignKey references another task
- departments : Many to Many field that References Department Model
- assignedStudents : Many to Many fields that References Students

## Properties
Properties allow access that values that would normally be called as functions
This allows you to essentially define derived variables

### is_overdue
returns true if the task is past due

### child_tasks
returns all child tasks of this task, includes grandchild,grandchild tasks, ect..
```python
        # Recursively collect children, used to figure out what would get removed with cascade delete  
        # https://stackoverflow.com/questions/35281293/recursively-collect-children-in-python-django
        @property
        def child_tasks(self):
            childTasks = self.children.all()
            if not childTasks:
                return None
            else:
                for task in childTasks:
                    if task.child_tasks:
                        childTasks = childTasks | task.child_tasks
                return childTasks
```

## Helper Functions
### updatePermissions(self,departmentSet,studentSet)
Updates task's object specific permissions given the task's deparmtents and assigned students, see object level permissions for more details

# Department
## Department Fields
- name : 200 char CharField
- description : 100 char TextField
- memberGroup : OneToOne relationship with Group
- leaderGroup : OneToOne relationship with Group

## Department Properties
- member_list : Returns the set of all students that are members of this department
- leader_list : Returns the set of all students that are leaders of this department

# Student
## Student Fields
- user : OneToOne relationship with django user object
- first_name : 200 char CharField
- last_name : 200 char CharField

## Student Helper Functions
- getMembership() : gets a list of all departments the student is a member of
- updateMembership(departmentSet) : updates the student's membership to the departments in departmentSet



