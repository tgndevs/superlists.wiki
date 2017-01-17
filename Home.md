# Goal

This is a Django project to exemplify how important is including testing into your software projects.
The application have been copied from [hjwp/book-example](https://github.com/hjwp/book-example).

# Getting started with the Django app
[![Build Status](https://travis-ci.org/tgndevs/testing-example.svg?branch=master)](https://travis-ci.org/tgndevs/testing-example)
[![Style Status](https://app.snap-ci.com/tgndevs/testing-example/branch/master/build_image)](https://app.snap-ci.com/tgndevs/testing-example/branch/master)
[![Coverage Status](https://coveralls.io/repos/github/tgndevs/testing-example/badge.svg?branch=master)](https://coveralls.io/github/tgndevs/testing-example?branch=master)
[![Code Climate](https://codeclimate.com/github/tgndevs/testing-example/badges/gpa.svg)](https://codeclimate.com/github/tgndevs/testing-example)
[![Code Health](https://landscape.io/github/tgndevs/testing-example/master/landscape.svg?style=flat)](https://landscape.io/github/tgndevs/testing-example/master)
[![Requirements Status](https://requires.io/github/tgndevs/testing-example/requirements.svg?branch=master)](https://requires.io/github/tgndevs/testing-example/requirements/?branch=master)
[![AUR](https://img.shields.io/aur/license/yaourt.svg)]()

Heroku deployment: https://testing-example.herokuapp.com 

## Install dependencies

For Production or Development environment:
```
pip3 install -r requirements.txt
```

For testing environment:
```
pip3 install -r requirements-test.txt
```

## Prepare the database:
To initialise the database execute:
```
python3 manage.py migrate
```

## Run server
To run the server execute:
```
python3 manage.py runserver 0.0.0.0:8000
```

# Guide

To deal with this project, we would need to complete these steps to build the guide of the project. All these steps may be candidate of being git branches.

Gruide proposal:

1. Create a Django app, hello-world-like app. Pull request.
1. Transform it to a web calculator with sum operation. Pull request.
1. Link it to heroku and deploy it.
1. Update calculator and make sum operation behave wrong. Pull request. See what happens in production (heroku).
1. Add unitary tests for calculator. Pull request. Correct code to pass tests. Update production (heroku).
1. Update calculator with modification that break unitary tests. Pull request. Check that it does not pass tests.
1. Add test coverage. Pull request. Require % to pass tests (?). Add tests if necessary.
1. Add linter. Pull request. Pass linter checkings.

# Branches

For any key step in the process of building this tested project we will be building branches and pull requests to exemplify the tasks being developed on each step.

The content of the process itself will be detailed in the README.md of the branch. The README.md of a branch for a specific step will include the content of the prior step and it will extend the content correspondingly.