Basecamp's Python GUI serves as a ground system allowing users to send telecommands to the cFS and to receive and display telemetry messages from the cFS. For convenience the main screen provides buttons to start and stop the cFS target.

![Basecamp start/stop cFS slide link error](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/wiki-ops-start-cfs.png)

### After the cFS is started use the main screen's _Send Cmd_ and _View Tlm_ drop down menus to send commands and view telemetry, respectively.
![Basecamp cmd/tlm slide link error](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/wiki-ops-cmd-tlm.png)

### File Browser simplifies transferring files between the ground and flight systems. The ground and flight menus are displayed when a selected file is _right-clicked_.
![Basecamp file browser slide link error](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/wiki-ops-file_browser.png)

### The _Demo App_ tutorial demonstrates how to manage an app using its command and telemetry interface.
![Basecamp demo app tutorial slide link error](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/wiki-ops-demo-tutorial.png)

### The _Command Sender_ tool is often used for hands-on exercises to simplify configuring and sending commands.
![Basecamp demo app tutorial slide link error](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/wiki-ops-demo-cmd-sender.png)

### The operational behavior is made possible because Basecamp's default cFS target includes the following 5 apps:
![Basecamp start/stop cFS slide link error](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/wiki-ops-apps-suite.png)

1. _**Command Ingest**_ receives commands from the Python GUI and publishes them on the cFS Software Bus  
2. _**Telemetry Output**_ receives telemetry messages from the Software Bus and sends them to the Python GUI
3. _**File Manager**_ performs directory and file management operations
4. _**File Transfer**_ sends and receives file to/from the Python GUI
5. _**Scheduler**_ sends periodic messages on the Software Bus to trigger app processing 