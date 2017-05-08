### Jacoco

To enable the JaCoCo plugin and XML reporting, add the following to the _build.gradle_ file:
```
//Enable the plugin
apply plugin: 'jacoco'

//Enable XML reports
jacocoTestReport {
  reports {
    xml.enabled true
    html.enabled true
  }
}
```

Get the results in xml and also html. The result html for the project looks like this:

![](https://github.com/pettomi/res/blob/master/jacocoresult.png)

If we got into the Neo4JReactiveSession we can see exactly which code blocks are not covered in the tests.

![](https://github.com/pettomi/res/blob/master/jacocoresultcode.png)

Red means it is not covered at all and green means it is covered. Now you know what tests are missing and you can write the tests you need.

After the test are written:

![](https://github.com/pettomi/res/blob/master/jacococoverageaftertests.png)

More green the better! :)

### SonarQube
Code coverage on the main page, after finishing test improvements.
![SonarQube Main Page Code Coverage](https://scontent.ftsr1-2.fna.fbcdn.net/v/t34.0-12/18387255_1392365537495695_735156754_n.png?oh=4ba57ce33f3ece4868aceed43ec778f7&oe=5912029E)

#### Details:
![SonarQube Code Coverage Page Section](https://scontent.ftsr1-2.fna.fbcdn.net/v/t35.0-12/18362356_1392364337495815_778330726_o.png?oh=da70c45e4a551fedda765bc09a68d715&oe=59121B20)
### Codecov.io
#### Coverage chart:
![Codecov.io Code Coverage Chart](https://scontent.ftsr1-2.fna.fbcdn.net/v/t35.0-12/18362781_1392368644162051_170138234_o.png?oh=8e6f4945def8ff3af4d0bb8616cabf17&oe=5911F93A)

#### Coverage and complexity informations on the modules:
![Codecov.io Coverage And Complexity Info](https://scontent.ftsr1-2.fna.fbcdn.net/v/t35.0-12/18362472_1392369870828595_135221562_o.png?oh=22e0b59f7b2917567f2c8b6c6d1bb5a6&oe=5911D942)

Codecov.io can display code coverage information with different types of graphs.

Sunburst:

![Codecov.io Sunburst Graph](https://codecov.io/gh/IET-Homework-Team/neo4j-drivers/commit/14b644a52ed46e1c6ee21502ff13bc8e3c59c17c/graphs/sunburst.svg)

Icicle:

![Codecov.io Icicle Graph](https://codecov.io/gh/IET-Homework-Team/neo4j-drivers/commit/14b644a52ed46e1c6ee21502ff13bc8e3c59c17c/graphs/icicle.svg)

Grid:

![Codecov.io Grid Graph](https://codecov.io/gh/IET-Homework-Team/neo4j-drivers/commit/14b644a52ed46e1c6ee21502ff13bc8e3c59c17c/graphs/tree.svg)