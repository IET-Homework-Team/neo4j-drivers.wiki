Setting up Gradle

Gradle is a build tool which downloads and build your dependencies. Similar to Maven but I found it much easier to set up a Gradle build than navigating in the Maven pom.xml. You can convert your Maven project to a Gradle project anytime you want, gradle can initialize itself from a pom.xml also. Gradle can be used from the command line where we can get the tasks by writing ‘gradlew tasks’. Tasks are basicly what gradle offers for you, they can be expanded by adding plugins to the gradle build like eclipse,java, or jacoco.
![](https://github.com/pettomi/res/blob/master/tasks.png)

The other way to use Gradle is from the Eclipse IDE. In the current version gradle is already installed but if you do not have it you can download the plugin from the Eclipse marketplace anytime. It has the same features than the command line version. The Eclipse plugin is very comfortable to use however if you encounter any problem most of the time only cmd can help you. ![](https://github.com/pettomi/res/blob/master/gradleplugineclipse.png)

Problems:
1. When I added jacoco to my gradle project it did not expand the tasks menu in eclipse nor in the cmd. I knew it added two new tasks but I could not run the tasks so I had to use the cmd. To run jacoco code coverage library I had to type  ‘.\gradlew jacocoTestReport’.

![](https://github.com/pettomi/res/blob/master/jacocorun.png)

2. Using Gradle build task I got an error that Java tools.java missing. The error was kin of vague and not easily understandable which led to a long internet search to find the root of the problem. So my gradle configuration java home was not set up, somehow it did not get it from eclipse. I went to the configuration to set up the java home library but when I selected the library still error. When I selected the right library I had to insert one extra ‘\’ to the end of the path to the library. Its really easy to miss these small things. After this it could run the build without errors. Build successful.

![](https://github.com/pettomi/res/blob/master/javahomeerror.png)







