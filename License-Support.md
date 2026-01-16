The Flogo Maven Plugin now supports license enforcement.

1. The linux binaries will be built in production  mode which will require license support. 
2. Windows/Mac binaries will be built in non-production mode which will run in the non production mode.

### License File support
The license file property should be only used if the apps getting build are serverless apps. For rest of the apps this approach is not recommended. The license file should be passed as environment variable or through volume mount 