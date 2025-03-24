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

# Working with Maven plug-in on build Systems
If you are a developer using Flogo VSCode Extension, then the pom.xml file will take the flogoVSCodeExtensionPath value automatically. No need to do any additional configurations. The Maven commands will work as-is.

Once you move the CI-CD space the Flogo VSCode Extension is no longer available. In this case you need to Flogo VSCode Extension file (.vsix) file to do the builds. For this 

1. Download the vsix file, as per your Operating System on your CI-CD system. This is the same file type which you used to install the extension in your VS Code.
 
2. Copy the absolute path to this vsix file and update this copied path in the the pom.xml flogoVSCodeExtensionPath property. 
Note : You can alternatively pass the path using the -D flag as well. 

3. Now the Flogo Maven plugin will use this vsix file to create the Flogo App builds.




