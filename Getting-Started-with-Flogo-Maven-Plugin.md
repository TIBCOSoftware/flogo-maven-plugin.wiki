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

# Working with Maven plug-in on Flogo VSCode Extension

If you are a developer using Flogo VSCode Extension, then the generated pom.xml file will take the **flogoVSCodeExtensionPath** value automatically from the installed extension.

There is no additional configuration required. The Maven commands will work as-is.

**Note**: After upgrading the Flogo VSCode Extension you will need to generate the pom.xml again. The folder for the older VSCode extension will be deleted on upgrading the extension and a new folder for the upgraded extension will be created. Before regenerating the pom.xml, backup any changes you may have done to properties and any other values as the existing pom.xml will be overwritten with default values. 

# Working with Maven plug-in on build Systems

Once you move to the CI-CD space the Flogo VSCode Extension is no longer available. In this case you will need the Flogo VSCode Extension file (.vsix) file to do the builds. For this 

1. Download the vsix file as per your Operating System of your CI-CD system. 
 
2. Copy the absolute path of this vsix file and update this copied path in the the pom.xml **flogoVSCodeExtensionPath** property. 
Note : You can alternatively pass the path using the -D flag as well. 

To pass it using -D you as below

mvn test -DflogoVSCodeExtensionPath=/home/build/flogo-vscode-linux-x64-1.2.0-836.vsix


3. Now the Flogo Maven plugin will use this vsix file to create the Flogo App builds.




