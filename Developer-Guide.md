# Prerequisites
This project requires the [Java 8 JDK](https://java.com/en/download/) and the [Play framework](https://playframework.com/).  As of this writing, we have used [IntelliJ IDEA](https://www.jetbrains.com/idea/) as our IDE for this project; however, it should be possible to use other development environments to work on this project if desired.

## Java 8
Java is available for download at [https://java.com/en/download/](https://java.com/en/download/).  Make sure to select the JDK, not the JRE.  Once installed, typing in `java -version` on the command line should produce something like the following:

```
> java -version
java version "1.8.0_45"
Java(TM) SE Runtime Environment (build 1.8.0_45-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.45-b02, mixed mode)
```

This application should work so long as the Java version begins with `1.8`.

## Play Framework
The Play framework is available for download at [https://playframework.com/download](https://playframework.com/download).  Detailed instructions on how to install the Play framework are available [here](https://playframework.com/documentation/2.3.x/Installing).

# Installation
To download the project files to your system, clone the repository to your system.  This can be accomplished through a GUI or executing `git clone https://github.com/wengdg/reefnexus.git` from the command line.  

Next, run `activator test` from the command line to verify that all tests pass before making any changes to the system.  (It is highly likely that not all tests will pass.)  If the tests pass, you should see something like the following at the end of the output:

```
[info] Passed: Total 3, Failed 0, Errors 0, Passed 3
[success] Total time: 34 s, completed Apr 21, 2015 12:29:23 PM
```

Once this is complete, import the project into IntelliJ IDEA or your IDE of choice.  In IntelliJ IDEA, the process is as follows:

```show image here```

# Development
If using IntelliJ IDEA, the coding standards for this project should already be configured for you.  Otherwise, the Checkstyle rules for this project are a combination of the guidelines in [Elements of Java Style](http://www.amazon.com/Elements-Java-Style-Reference-Library/dp/0521777682/) and some supplementary rules defined [here](http://philipmjohnson.github.io/ics613s15/morea/coding-standards/reading-class-coding-standards.html).  The Checkstyle configuration file for this project is available [here](http://philipmjohnson.github.io/ics613s15/morea/coding-standards/checkstyle.xml).

To run the Checkstyle tests, open IntelliJ IDEA, then open **Analyze** > **Inspect Code...**.  

```image here```

Next, click **OK** in the window that appears.

```image here```

The results of the analysis should appear in the IDE.

```image here```

# Deployment
This application is currently deployed on Heroku at [http://www.reefnexus.com](http://www.reefnexus.com).  To make changes to the deployed application, first notify [Danny Weng](https://github.com/wengdg) to acquire permission to modify the Heroku deployment, then follow the instructions [here](https://devcenter.heroku.com/articles/git) to set up a Git remote for the Heroku site.

Once the remote is set up, type in `git push heroku master` to push your code to the Heroku server.