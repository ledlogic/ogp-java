ogp-java
========

Open Graph protocol java library.

This is a java library for gathering, persisting, and rendering open graph tags from HTML.

## Building

Requires JDK 8 or later and Maven 3.6.3 or later.

| Command | Result |
| --- | --- |
| `mvn package` | Compiles, runs the tests, and builds `target/ogp-java-0.1.jar` |
| `mvn test` | Compiles and runs the tests |
| `mvn javadoc:javadoc` | Generates the API docs in `target/reports/apidocs` |
| `mvn -Prelease package` | Also builds the sources and javadoc jars |
| `mvn install` | Installs the jar into your local Maven repository |
| `mvn clean` | Removes `target/` |

To use it from another Maven project after `mvn install`:

```xml
<dependency>
  <groupId>com.github.ledlogic</groupId>
  <artifactId>ogp-java</artifactId>
  <version>0.1</version>
</dependency>
```
