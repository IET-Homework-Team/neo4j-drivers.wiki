# Setting up Codacy
1. Sign in with a GitHub account that has the required privileges for the given project.
1. If you want to create an organization and use that for your project, you can create it now, or after adding the project. (In this case, you have to transfer the project later.)
1. Add your project
   * If your GitHub project isn't showing up, you may have to use the import function where you have to give an URL pointing to the repository. (This is what happened in our case, when we used an organization repo.)
1. After this, you can add a post-commit hook to GitHub, which will trigger code analysis immediately after performing a push. 

# Setting up SonarQube with Gradle
If you want to use SonarQube for code analysis, you have the choice of using a server of your own or the online SonarQube service.
## Using a local server
Requirements: Java 8 (or higher) installation on the server machine
1. Download the [SonarQube](https://www.sonarqube.org/) server and install it.
1. Add the SonarQube plugin to Gradle by adding the following line to _build.gradle_:
`plugins {
  id "org.sonarqube" version "2.4"
}`
1. Start the SonarQube server
1. Use the `gradle sonarqube` (or on Windows: `gradlew.bat sonarqube`) command to start the build (if necessary) and the analysis.

## Using the online service
1. Log in to [SonarQube](https://sonarqube.com) with a GitHub account.
1. Set up Travis-CI to request code analysis with the SonarQube Gradle plugin after a build. (More info about the necessity of the steps below are here.)
   1. [Generate a token](https://sonarqube.com/account/security/) (This is necessary for giving Travis permissions to initiate the analysis.)
   1. Encrypt the token with the _travis encryption tool_.
   1. Tell Travis-CI to use the plugin by adding the following lines to the _.travis.yml_ file:
   ```
   addons:
     sonarqube:
       organization: "your-sonarqube-organization"
       token:
         secure: "your-encrypted-token"
   script:
     - ./gradlew sonarqube
   cache:
     directories:
       - '$HOME/.m2/repository'
       - '$HOME/.sonar/cache'
       - '$HOME/.gradle'
       - '.gradle'
   ```
1. Add the SonarQube plugin to Gradle by adding the following to the _build.gradle_ file:
   ```
   plugins {
     id "org.sonarqube" version "2.4"
   }
   ```
   It is advised to put the code above to the beginning of the file, because only certain blocks can precede a _plugins_ block and putting anything else in front of it will cause an error when Gradle is building the project.
1. Perform a git push

***

We used the online service for code analysis. This screenshot shows the state of the project after we finished it. We considered the code duplications as false positives. There were 3 more remaining issues, but these were pusposely left like that. (More details on these are in the GitHub issues.)

![SonarQube Project Page](https://scontent.ftsr1-2.fna.fbcdn.net/v/t35.0-12/18362545_1392359767496272_661308250_o.png?oh=71da3664445fa6193086195ded9b871b&oe=5911BC24)

# Setting up FindBugs plugin in Eclipse

It would be so good to know where are or where can be problems in your code. This little tool helps you find those bugs which could have been hours of your time or in worse case you would have never found, just after deployment. You can download this plugin to Eclipse from the marketplace and after that you only have to click on the findbugs option in your project and it finds the problems in your code.

![](https://github.com/pettomi/res/blob/master/finbugstutorial.png)

When I run it on our project it only found one bug in the code:

![](https://github.com/pettomi/res/blob/master/findbugscode.png)

You can also see an explanation of the bug:

![](https://github.com/pettomi/res/blob/master/findbugs%20explanation.png)
