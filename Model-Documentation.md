# Task
## Model Fields
- summary : 200 char CharField
- detail : 1000 char TextField
- is_complete : boolean field
- date_created : DateTimeField (auto populates with current time on instance creation)
- deadline: DateTimeField (Nullable)
- priority : IntegerField (Choices 1,2,3 correspond to High,Medium,Low priority)
- parent_task : ForeignKey references another task
- department : 200 char CharField (limited to department choices) (will be removed in future version)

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



