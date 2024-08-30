This guide will help you set up and use the **Init Sources Maven Plugin** in your Maven projects.

## Prerequisites

- **Java Development Kit (JDK)**: Install JDK 8 or later.
- **Maven**: Install Apache Maven 3.6.0 or later.

## Setting Up the Plugin

To integrate the **Init Sources Maven Plugin** into your project, follow these steps:

### Add the Plugin to Your `pom.xml`

Include the plugin in your Maven project's `pom.xml` under the `build` section:

```xml
<build>
  <plugins>
    <plugin>
      <groupId>io.github.lengors</groupId>
      <artifactId>init-sources-maven-plugin</artifactId>
      <version>1.0.0</version> <!-- replace with the latest version -->
      <executions>
          <execution>
            <id>default-initSources</id>
            <goals>
              <goal>init-sources</goal>
            </goals>
            <phase>initialize</phase> <!-- Optional -->
        </execution>
      </executions>
      <configuration>
        <compileSourceRoots>
          <compileSourceRoot>generated-sources/generated</compileSourceRoot>
        </compileSourceRoots>
        <testCompileSourceRoots>
          <testCompileSourceRoot>generated-test-sources/generated</testCompileSourceRoot>
        </testCompileSourceRoots>
        <skip>BOTH</skip> <!-- Skip both compile and test source root modification -->
      </configuration>
    </plugin>
  </plugins>
</build>
```

Replace the version number with the latest available, and adjust the configuration parameters based on your project’s requirements.

### Build Your Project

Once the plugin is added, build your project to ensure everything is correctly configured:

```bash
mvn clean install
```

This command compiles your project, installs dependencies, and ensures that the plugin is set up properly.

### Running the Plugin

The plugin is executed automatically during the build process based on the phase you configured in your `pom.xml` (e.g., `initialize`). To manually trigger the plugin, you can run:

```bash
mvn initialize
```

This will apply the configured source roots for compile and test-compile phases.

## Example Configurations

Here are a few example configurations to help you get started:

### Basic Configuration

A minimal setup with custom source directories:

```xml
<configuration>
  <compileSourceRoots>
    <compileSourceRoot>src/main/generated</compileSourceRoot>
  </compileSourceRoots>
  <testCompileSourceRoots>
    <testCompileSourceRoot>src/test/generated</testCompileSourceRoot>
  </testCompileSourceRoots>
</configuration>
```

### Skipping Specific Source Roots

To skip modifying the compile source roots but still modify the test-compile source roots:

```xml
<configuration>
  <skip>COMPILE</skip>
  <testCompileSourceRoots>
    <testCompileSourceRoot>src/test/custom</testCompileSourceRoot>
  </testCompileSourceRoots>
</configuration>
```

## Troubleshooting

If you encounter any issues while using the **Init Sources Maven Plugin**, refer to the [Troubleshooting](./Troubleshooting) section of the documentation for common problems and solutions.

For detailed API documentation, visit the [Javadoc](https://javadoc.io/doc/io.github.lengors/init-sources-maven-plugin) page.