Following is instructions on how to clone and set up this repository to make changes.

# Cloning in the Repository
Go to the directory where you want to create the workspace in a terminal
execute:
```
git clone https://github.com/mtulepkaliev/CS3300PROJ.git
```
This will clone in the github repo to a folder in the working directory named CS3300PROJ.

# Setting up python venv
Change directory into the CS3300PROJ folder.
run
```
python3 -m venv venv
```
to create a virtual environment.

```
source venv/bin/activate
```
to activate the venv

``` pip install -r requirements.txt ```
to install the required packages.

# Propagating migrations
To apply all database migrations to bring your local copy of the db to match the structure defined, run ```python manage.py migrate```

# Running the app
To run the server open a new terminal window and enter ``` python manage.py runserver ```.

you should now be able to access the website at http://127.0.0.1:8000

# Users
Note that any users that are not created through the website's registration page will break the site unless the following is done:
- A student object is created for the user (this can be done through the django admin page)
- The user is added to the student group (this can be done through the django admin page)
- The user is granted manage_student permissions for the student instance tied to their user (this can be done through the django admin page)

# Assigning department leadership and admin status
Currently the only way to make someone a department leader or admin is through the django admin page.
To make someone a department leader add them to the leader group for the department.
To make someone a department admin add them to the admin group.
