This sample pom.xml uses latest maven plugins versions and some useful dependencies (tests, lombok, ...) so it's useful to bootstrap a new projet or update an existing project needing some upgrades.

Latest maven plugins : https://maven.apache.org/plugins/index.html  

All versions of plugins and dependencies are handled in pluginManagement and dependencyManagement so there are easily movable in a parent for a multi modules project.

Plugin [org.codehaus.mojo:versions-maven-plugin](https://www.mojohaus.org/versions-maven-plugin/) with help of maven-enforcer-plugin allows to check available updates (plugins, dependencies, properties, parent, ...), generate report, automatically update your pom files.
Useful commands in terminal to leverage versions-maven-plugin :
- Check all updates : `mvn versions:display-parent-updates versions:display-dependency-updates versions:display-plugin-updates versions:display-property-updates -DprocessDependencyManagementTransitive=false`
- Generate reports in `target/site/*-updates-report.html`: `mvn versions:dependency-updates-report versions:plugin-updates-report versions:property-updates-report -DprocessDependencyManagementTransitive=false`
- Automatically update parent and properties : `mvn versions:update-parent versions:update-properties`


Bash :
```bash
mvn -DprocessDependencyManagementTransitive=false \
  versions:display-parent-updates \
  versions:display-dependency-updates \
  versions:display-plugin-updates \
  versions:display-property-updates
  
mvn -DprocessDependencyManagementTransitive=false \
  versions:dependency-updates-report \
  versions:plugin-updates-report \
  versions:property-updates-report
  
mvn versions:update-parent versions:update-properties
```

MS Batch :
```cmd
mvn -DprocessDependencyManagementTransitive=false ^
  versions:display-parent-updates ^
  versions:display-dependency-updates ^
  versions:display-plugin-updates ^
  versions:display-property-updates
  
mvn -DprocessDependencyManagementTransitive=false ^
  versions:dependency-updates-report ^
  versions:plugin-updates-report ^
  versions:property-updates-report
  
mvn versions:update-parent versions:update-properties
```

Standalone launch (without editing pom.xml) :  
`mvn org.codehaus.mojo:versions-maven-plugin:2.15.0:display-property-updates -DprocessDependencyManagementTransitive=false`