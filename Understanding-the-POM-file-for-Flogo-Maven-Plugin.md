# Flogo Maven POM Configuration

1. Group ID - Default value is com.tibco.flogo. You can change it to value required for your organization.
2. ArtifactId - The artifactID will be generated from the Flogo App name.
3. Version - The version will be generated same as the Flogo App version.
4. packaging - Keep the packaging value as **flogo**. Do not change this value
5. Flogo custom maven plugin. 
   The Flogo custom maven plugin is defined under the reporting and the build section of the POM file. Do not remove the entry. 
6. The configuration for the Flogo Maven plugin is mapped to the Maven properties. The list of supported properties are listed in the section below. You can change the value as each execution by passing the appropriate value when running the Maven command using the syntax _-Dproperty=value_

# Supported Properties for Flogo Maven Plugin

| Property Name | Supported Values | Applicable to Maven Lifecycle | Description | 
| --- | --- | --- | --- |
| flogoVSCodeExtensionPath | Path to the the Flogo VSCode Extension Folder (Auto-generated in VSCode) or Path to the VSIX File | compile |This path is required to build the binary. The VS Code CLI and the base and connectors will be extracted from this path to build the binary.|
|customFlogoExtensionsDirPath|Folder where the custom extensions used by the Flogo App are located|compile| Provide the path to the directory  where the custom extensions used by the Flogo apps are located. This value will be the same as _Flogo › Extensions: Local_ in the Visual Studio Code settings. This is optional. If no extensions  are used then keep the field as empty. |
|failIfNoTests|Fail the test and package goal if no tests are added for the Flogo app |test|The test lifecycle phase will fail if not tests are defined for the App.|
|skipTests|Skip running the tests|test|The test phase will be skipped even if there are tests defined for the Flogo app |
|emsHome|Directory of EMS Home|compile|If your Flogo App is using EMS Connector then set this property pointing to the EMS Home. This value will be same as the value set the Local Runtime of the Flogo VSCode Extension.  If EMS connector is not used then keep the field as empty. |
|mqHome|Directory of EMS Home|compile|If your Flogo App is using IBM MQ Connector then set this property pointing to the IBM MQ Home. This value will be same as the value set the Local Runtime of the Flogo VSCode Extension.  If EMS connector is not used then keep the field as empty. |
|selectiveTestSuites|Comma seperated list of test suites|test|To run only selected test suites from the list of test suites defined in the _*.flogotest file_ you can use this property. The list of test suites should be comma seperated. If the field is empty then the test phase will run all the test suites defined for the App |
|saveActivityInputOutput|true or false|site|This field when set to true capture the activity input and output for each test case run. Note that if your activity input or output contain any sensitive data then that will also be captured as part of it. You can see the input and output as part of the **Activity IO Report.html** in the site folder |
|deploymentTarget|tibco-platform|package|If the deployment target is set to **tibco-platform** then the deployment artifact for tibco platform will be generated as part of package phase. The file created will be a zip file which can be imported in the Tibco platform though Control Plane UI or Flogo Capability Data Plane Platform API|
|tibcoPlatformBuildTags|Comma seperated tags|package|The tags defined here will be added to the Flogo App build deployed in the Tibco Platform|
|customFQImage|Fully Qualified Custom Container Image Name|package|Specifies the fully qualified custom container image (including registry, namespace, and tag) to be packaged in the deployment ZIP for deploying the Flogo app to the TIBCO Platform.|
|licenseFile|Path to the license File|compile| If the license file is provided then it will be embedded in the binary. Note that this is special case for supporting serverless application. Keep the value as empty if its not required. It is recommended to pass the license file by environment variable or volume mounts when running the Flogo binary|




![SCR-20250321-qjen-2](https://github.com/user-attachments/assets/2ba5ffba-e876-4171-b229-c85918584754)
