# Supported Properties for Flogo Maven Plugin

| Property Name | Supported Values | Applicable to Maven Lifecycle | Description | 
| --- | --- | --- | --- |
| flogoVSCodeExtensionPath | Path to the the Flogo VSCode Extension Folder (Auto-generated in VSCode) or Path to the VSIX File | compile |This path is required to build the binary. The VS Code CLI and the base and connectors will be extracted from this path to build the binary.|
|customFlogoExtensionsDirPath|Folder where the custom extensions used by the Flogo App are located|compile| Provide the path to the directory  where the custom extensions used by the Flogo apps are located. This value will be the same as _Flogo › Extensions: Local_ in the Visual Studio Code settings. This is optional. If no extensions  are used then keep the field as empty. |
|failIfNoTests|Fail the test and package goal if no tests are |||





![SCR-20250321-qjen-2](https://github.com/user-attachments/assets/2ba5ffba-e876-4171-b229-c85918584754)
