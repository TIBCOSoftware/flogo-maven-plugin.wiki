# Running the first app

To get started with the Flogo Maven plugin
1. Generate the POM File. Refer to [Generating the POM File](https://github.com/TIBCOSoftware/flogo-maven-plugin/wiki/Generating-the-POM-File)
2. Open the Terminal/Command Prompt.
3. Run the Maven Commands
*  mvn compile - This will generate the Flogo binary in the target folder.
*  mvn test - This will run the unit tests defined in the .flogotest file for the App.
*  mvn site - This will generate the reports.
*  mvn package - This will generate the Tibco Platform Build zip file if the deploymentTarget is set to tibco-platform 

# Changing the properties

The Flogo Maven plugin externalizes all the plugin configuration to Maven properties. You can changes the property value during execution by passing the properties using the -D flag in the syntax -Dproperty=value

For e.g,
If your project has two test suites TestSuite1 and TestSuite2 and you want to run only one test suite **TestSuite1** then you can run the test command as following

mvn test -DselectiveTestSuites=TestSuite1

