# Prerequisites
This project requires [Java 8](https://java.com/en/download/) and the [Play framework](https://playframework.com/).  As of this writing, we have used [IntelliJ IDEA](https://www.jetbrains.com/idea/) as our IDE for this project; however, it should be possible to use other development environments to work on this project if desired.

# Installation
After using `git clone` to download the project files to your system, run `activator test` to verify that all tests pass.  (It is highly likely that not all tests will pass.)  Once this is complete, import the project into IntelliJ IDEA or your IDE of choice.

# Development
If using IntelliJ IDEA, the coding standards for this project should already be configured for you.  Otherwise, the Checkstyle rules for this project are available [here](http://philipmjohnson.github.io/ics613s15/morea/coding-standards/checkstyle.xml).

# Deployment
This application is currently deployed on Heroku at [http://www.reefnexus.com](http://www.reefnexus.com).  To make changes to the deployed application, first notify [Danny Weng](https://github.com/wengdg) to acquire permission to modify the Heroku deployment, then follow the instructions [here](https://devcenter.heroku.com/articles/git) to set up a Git remote for the Heroku site.