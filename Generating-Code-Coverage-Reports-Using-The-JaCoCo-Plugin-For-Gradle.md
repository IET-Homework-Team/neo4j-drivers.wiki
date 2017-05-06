To enable the JaCoCo plugin and XML reporting, add the following to the _build.gradle_ file:
```
//Enable the plugin
apply plugin: 'jacoco'

//Enable XML reports
jacocoTestReport {
  reports {
    xml.enabled true
    html.enabled false
  }
}
```

### SonarQube

### Codecov.io
