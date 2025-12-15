### NASA’s cFS github repository provides the following resources for learning how to develop apps:
* The [Sample App](https://github.com/nasa/cFS/tree/main/apps) included in the cFS Bundle provides the minimal functionality required by most apps and illustrates the application’s structural design, control flow, and data flow.
* The [cFS Github home page](https://github.com/nasa/cFS) contains links to the cFS build information as well as links to the _cFS Application Developers Guide_ and the _cFS Command & Telemetry GUI_.

## Basecamp builds upon the NASA resources
* NASA apps must have Electronic Data Sheet (EDS) command and telemetry specifications to build and run within Basecamp.
* Basecamp’s _Create App_ and _NASA Proxy App_ tools automate the processes for creating and integrating NASA apps with EDS specs so there is no additional work required.

### 1. Create new NASA style apps
* Launch the Create App tool from Basecamp's main menu **File->Create App...** and select the _NASA World_ template. This creates a ‘Hello World’ app modeled after NASA’s Sample App.  After this app is created and installed a _NASA World_ tutorial is added to the main menu’s _Tutorials_ dropdown that has hands-on coding lessons.

![Create NASA style app link error](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/wiki-nasa-app-create.png)

### 2. Add NASA apps to Basecamp
* The _NASA Proxy App_ tool downloads NASA apps from their github repos and integrates them with the Basecamp cFS target.
* When this tool is launched from the main menu **File->Download NASA App...** a list of available NASA apps in presented to the user.    

![Create NASA style app link error](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/wiki-nasa-app-github.png)

### 3. Basecamp’s built-in tutorials describe in detail how to work with the tools mentioned above. The main menu **Tutorials** include:
* _Build and Run the cFS_
* _Add Apps from Github_
* _Create and Code Apps_
