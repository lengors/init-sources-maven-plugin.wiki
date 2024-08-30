The **Init Sources Maven Plugin** is designed to offer flexibility in managing source roots for Maven-based Java projects. Below is a guide on how to use and configure the plugin effectively.

### Configuring Compile Source Roots

To reset and define custom compile source roots in your Maven project, include the plugin in your `pom.xml`:

```xml
<plugin>
    <groupId>io.github.lengors</groupId>
    <artifactId>init-sources-maven-plugin</artifactId>
    <version>1.0.0</version>
    <executions>
        <execution>
            <goals>
                <goal>init-compile-sources</goal>
            </goals>
            <configuration>
                <compileSourceRoots>
                    <compileSourceRoot>${project.basedir}/src/generated/java</compileSourceRoot>
                </compileSourceRoots>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Configuring Test Compile Source Roots

To manage test compile source roots, configure the plugin similarly:

```xml
<plugin>
    <groupId>io.github.lengors</groupId>
    <artifactId>init-sources-maven-plugin</artifactId>
    <version>1.0.0</version>
    <executions>
        <execution>
            <goals>
                <goal>init-test-sources</goal>
            </goals>
            <configuration>
                <testCompileSourceRoots>
                    <testCompileSourceRoot>${project.basedir}/src/generated-test/java</testCompileSourceRoot>
                </testCompileSourceRoots>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Conditional Skipping

If you want to skip the resetting of source roots conditionally, you can use the `skip` parameter:

```xml
<plugin>
    <groupId>io.github.lengors</groupId>
    <artifactId>init-sources-maven-plugin</artifactId>
    <version>1.0.0</version>
    <executions>
        <execution>
            <goals>
                <goal>init-compile-sources</goal>
                <goal>init-test-sources</goal>
            </goals>
            <configuration>
                <skip>COMPILE</skip>
                <!-- Possible values: COMPILE, TEST_COMPILE, BOTH -->
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Modifying Configuration

The plugin can be customized further based on your project needs:

- **Source Root Paths**: Adjust the paths in `compileSourceRoots` and `testCompileSourceRoots` to match your project structure.
- **Execution Phase**: You can change the execution phase if you need the plugin to run at a different stage in the Maven lifecycle.

### Integrating with CI/CD

To ensure consistent behavior across environments, include the plugin configuration in your `pom.xml`. This way, the plugin will automatically run during your CI/CD pipelines, maintaining your custom source root settings across different environments.

For a detailed breakdown of the plugin's goals and their configurations, refer to the [plugin documentation](https://github.com/lengors/init-sources-maven-plugin/wiki).