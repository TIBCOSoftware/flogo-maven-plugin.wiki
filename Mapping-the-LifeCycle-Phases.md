| Phase        | Flogo Life Cycle           | Description  |
| ------------- |:-------------:| :-----|
| build     | Build the Flogo application binary | Running the Maven build goal will create the flogo binary file. The file will be created in the target folder. |
| test      | Runs the Flogo Unit Tests       |   Running the Maven test goal will run the <app name>.flogotest file against the binary build 
| package | Generates the  Tibco platform deployment  artifacts   | The package phase will generate Tibco platform deployment artifact if the **deploymentTarget** is set as **tibco-platform**. The file created will be a zip file which can be imported in the Tibco platform though Control Plane UI or Flogo Capability Data Plane Platform API |
| site | Generates Test and coverage report for Flogo apps.     |    Generate the reports |
