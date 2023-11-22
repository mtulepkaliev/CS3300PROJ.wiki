# Testing
## Creating Unit Tests
Testing was implemented using the django test framework and selenium.

Django tests were based off of those found in in class resources

[Django Testing Tutorial Used for URL and View Testing](https://learndjango.com/tutorials/django-testing-tutorial)

Selenium tests were based off the following link which defined a class that can be extended to create selenium tests
[Selenium Test Tutorial](https://python.plainenglish.io/django-selenium-writing-integration-tests-21e2051c65b8)

Furthermored, django documentation was generally helpful in understanding how to use the testing framework
[Django Docs](https://docs.djangoproject.com/en/4.2/topics/testing/tools/)

Tests were created to test creation of models, view and url accesiblity.

Additonally selenium tests were created to test ability to create a user and login on the actual website, and make sure that list views disaplyed expected information.
## Code Coverage
Code coverage was implemented using the coverage package for python
after installation coverage can be run using the following command
```shell
coverage run --source='.' manage.py test task_tracker
```

I wrote a script to run the coverage command and generate a report, the script can be found in the scripts folder and is named coverage.sh, it genereates a report titled coverage_report.txt

Current code coverage is 74%
## Github Continuous Integration
Github actions was used to implement continuous integration for the project

For djanog tests, the github action template for django was used and works great

Once selenium tests were added the .yaml file needed to be modified since selenium requires a browser and driver to run
This [https://www.rockandnull.com/django-selenium/](link) was used to figure out how to set up selenium tests with github actions.
It makes use of the [https://github.com/marketplace/actions/setup-chromedriver](setup-chromedriver) action to install chromedriver and now works.