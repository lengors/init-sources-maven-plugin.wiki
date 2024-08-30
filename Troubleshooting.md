This page offers solutions to common issues that might arise when using the **Init Sources Maven Plugin**.

### Common Issues

#### Source Roots Not Resetting or Setting Correctly

If the source roots are not being reset or set as expected, verify the following:

- **Configuration**: Ensure that the `compileSourceRoots` and `testCompileSourceRoots` are correctly defined in your `pom.xml`.
- **Execution Phase**: Check that the plugin's execution phase is correctly set, typically during the `initialize` phase.

#### Conditional Skipping Not Working

If the conditional skipping feature is not functioning as expected:

- **Check the `skip` Parameter**: Ensure that the `skip` parameter is correctly set to `COMPILE`, `TEST_COMPILE`, or `BOTH` as needed.
- **Maven Profile**: Make sure any Maven profiles or conditional logic in the `pom.xml` do not override or conflict with the skip settings.

### Debugging Tips

- **Verbose Logging**: Use `-X` with Maven commands to enable verbose logging, providing more detailed error information.

If problems persist, consider raising an issue on the [GitHub repository](https://github.com/lengors/init-sources-maven-plugin/issues) with detailed information about your setup and the errors encountered.