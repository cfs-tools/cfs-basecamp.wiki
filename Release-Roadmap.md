Basecamp’s app store paradigm relies on Electronic Data Sheets (EDS).  In 2023 when Basecamp was created, the only publicly available cFS release with an EDS toolchain was maintained by Joe Hickey at [cFS with EDS](https://github.com/jphickey/cfe-eds-framework). This repo uses the following version of cFS:

<img width="843" height="24" alt="Image" src="https://github.com/user-attachments/assets/ecd8024d-71a6-4cbc-8a90-2707d07fa312" />

The plan for Basecamp is to update to the latest cFS version after the EDS toolchain is integrated into the cFS build system.  In February 2026 NASA released version 7.0 that contains EDS definitions, however integrating the EDS toolchain is the responsibility of the user.  Updating Basecamp to this release is possible (not necessarily ideal), however cFS 7.0’s table service does not work. 

Table services are required for Basecamp NASA app demos and lessons; therefore, the current plan is to wait for a cFS release that at a minimum restores table services and ideally natively includes the EDS toolchain. 
