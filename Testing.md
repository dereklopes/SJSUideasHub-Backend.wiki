# Introduction
Testing is an integral part of any project. Having good tests allows you to be able to verify if changes breaks existing features. As well, it ensures that your contribution will continue to work over the course of the project, even if you no longer contribute.

# Testing with Django
The Django framework has a built in testing framework that allows users to easily test their projects without worrying about setting up test architecture. You can run all test suites by running:
```
python manage.py --settings=IdeasHubProject.settings.dev_{your-name}_settings.py
```
This will search for an run all test cases within the project directory. Each time tests are run, a testing database is set up and tested against. This ensures that there is no left over data in the database after running tests.

# Travis CI
This project utilizes the Travis CI testing tools that are integrated into GitHub (free for open source projects like this one). Every push to a branch and every pull request update is tested. All the Travis CI configuration is kept at the root of the project directory in `.travis.yml`.

Currently, Travis will stage the code, install dependencies (or use cache), make database migrations, and run all test suites.

# Testing best practices
We strive to get 100% code coverage of our tests. When adding a new feature, you should include tests that cover 100% of your code. It is your responsibility to write tests for your features.

If you do not include tests for your new code, your pull request will be declined. If you do not pass existing tests (on Travis CI), your pull request will not be merged. Under no circumstances should code be merged that does not pass tests.

Before pushing to GitHub, you should test your code locally. All pushes are tested by Travis, but you should not rely on that as your only tests. Not only would that slow you down but it mucks up commits.