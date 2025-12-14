NASA’s cFS github repository provides the following resources for learning how to develop apps:
* The [Sample App](https://github.com/nasa/cFS/tree/main/apps) included in the cFS Bundle provides the minimal functionality required by most apps and illustrates the application’s structural design, control flow, and data flow.
* The [cFS Github home page](https://github.com/nasa/cFS) contains links to the cFS build information as well as links to the _cFS Application Developers Guide_ and the cFS Command & Telemetry GUI.

Basecamp builds upon these resources however NASA apps must have Electronic Data Sheet (EDS) command and telemetry specifications to build and run within Basecamp. Basecamp’s _Create App_ and _NASA Proxy App_ tools automate the processes for creating and integrating NASA apps with EDS specs so there is no additional work required.

To create a new NASA style app, launch the Create App tool from Basecamp's main menu **File->Create App...** and select the _NASA World_ template. This creates a ‘Hello World’ app modeled after NASA’s Sample App.  After this app is created and installed a _NASA World_ tutorial is added to the main menu’s Tutorial dropdown that has hands-on coding lessons.

The _NASA Proxy App_ tool downloads apps from their NASA github repo and integrates them with the Basecamp cFS target.  When this tool is launched from the main menu **File->Download NASA App...** a list of available NASA apps in presented to the user.    

Basecamp’s built-in tutorials describe in detail how to work with the tools mentioned above. The main menu **Tutorials** include:
* _Build and Run the cFS_
* _Add Apps from Github_
* _Create and Code Apps_
