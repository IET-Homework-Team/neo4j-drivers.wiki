For this to work, we need to download and install some plugins for Eclipse. By using Eclipse Mars, support for git is already implemented, so it doesn't need further actions, but the two plugins we need are:

![](http://www.vogella.com/tutorials/EclipseGradle/img/xmarketplace_buildship.png.pagespeed.ic.P01REM2ip_.png)

use Buildship Gradle to handle the project itself, and:

![](http://junit-tools.org/images/getting_started/marketplace.png)

for easy testing.

After the environment is ready we can Import the project.
To do so navigate to File->Import and there Projects from Git

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18386528_1663142000381277_427955638_n.png?oh=3f3a07790a425b030c3f823a2fe49dd4&oe=5912194B)

Here we clone the URI, for us, this is https://github.com/IET-Homework-Team/neo4j-drivers

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18360426_1663143397047804_585258360_n.png?oh=c1e0e9adcf05eaee5d3344499a5eb771&oe=5911BCB6)

Note that you need to have a proper authentication!

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18361010_1663144490381028_244355906_n.png?oh=b13312d7aad7b1b69692848ed4d67b2e&oe=5911B4B2)

On the next page you get the option to select the branch you want to work on, after that the project needs a local directory and a working name.

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18360780_1663145933714217_1715843386_n.png?oh=2b262b85be728a5287886a94e5b42edf&oe=591224F1)

After setting those we can add the project as a general one to the Exlipse workspace.

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18424700_1663147447047399_1969629606_n.png?oh=bbcaea5e69887194cdd2f602efbcbe1e&oe=5911DB01)

This is the project we have now, but this is not a built Gradle one yet!
Right click on the project, and hover Configure, here we get the option to Add Gradle Nature

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18387261_1663148607047283_552738476_n.png?oh=1f7ce72d506883822a3b6202cb2a6c96&oe=5912F40B)

This can take several seconds, but after the process is done our project structure changes a lot, each modul got separated:

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18386751_1663151430380334_556863061_n.png?oh=611f525a6f090cbe844800da46abcee1&oe=5911BD53)

Here we can select the java file we want to run, right click it, hover Run As, and choose JUnit Test.

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18360562_1663153490380128_1459307806_n.png?oh=ac3285fd694eadf937860b799ea86625&oe=5912E2C4)

As a result we switch to the JUnit tab, where we see the test summary.

![](https://scontent.fbud2-1.fna.fbcdn.net/v/t34.0-12/18360918_1663154377046706_282099024_n.png?oh=cbb95ef503708abac3707db9ca81adc7&oe=5912F388)

The only thing to expand the existing tests it to edit the file, and rerun the tests, or just select one of them to run separately.