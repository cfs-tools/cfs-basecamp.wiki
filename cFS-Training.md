The Open STEMware Foundation offers cFS training. Its goal is to provide free training to educational institutions and reasonably priced training to commercial companies. Virtual and on-site training is available. Please send an email to open.stemware@gmail.com to discuss your specific training needs. [Donations](https://www.paypal.com/ncp/payment/DDUBUHGU69YZ2) [Donations](https://www.paypal.com/US/fundraiser/charity/4791620) are also appreciated to support the creation and distribution of free educational material. The following courses are available:

## cFS Overview
* Introduce flight software concepts
* "What is the cFS? When and why should I use it?"
* Learn the cFS architecture and its app-centric model
* Introduce the cFS Framework services
* "What is the _Operations Service App Suite_ and why should I care?"
* "What is the cFS Basecamp training environment and how can I use it?"
## cFS Application Development
The goal of this course is to teach how to design and implement cFS applications. However, there are design options to consider so this course can be tailored to meet your specific needs. NASA apps use a functional design and Basecamp apps use an object-based design with a shared application framework library. Both designs are implemented in C.  Either or both design strategies can be taught. Basecamp's File Manager app (FILE_MGR) is a refactorization of NASA's File Manager app (FM). The design and implementation details can be analyzed to highlight the pros and cons of each approach. Hands on coding exercises using Basecamp are available for either application design approach.
## Engineering cFS Flight Software Systems 
These courses are under development and will be matured and customized based on user demand. The courses are structured around the functional groups of apps shown in the Mission Application diagram below. A fictious spacecraft called _SimpleSat_ provides a context for how groups of apps can solve mission specific requirements. 

![cFS Mission Apps](https://github.com/cfs-tools/cfs-basecamp/blob/develop/docs/images/cFS-Mission-Apps.png)

## Systems Engineering topics include
1. Decomposing mission functional and hardware interface requirements into a cFS architecture 
2. Creating a synchronous system using the Scheduler app
3. Identifying and using essential ops use cases for analysis, design and testing  
4. App reuse, repurpose, and creation analysis
5. Data Management
   * Onboard file management
   * File transfer between flight and ground
   * Managing stored and real-time data
   * Managing packet flow rates with "filter tables"
6. Payload Management App/Interface Design 
   * Hands on projects available 
7. Autonomous Operations
   * How to use the Stored Command and Limit Checker apps for ops
   * Ideas for creating a mission-specific Systems Manager app
8. Fault Detection Isolation and Recovery (FDIR)
   * How to use the Stored Command and Limit Checker apps for FDIR
9. Creating a closed-loop attitude control software system with the [42 Simulator](https://github.com/ericstoneking/42)
10. Health & Safety
    * How to use the Checksum and Health & Safety apps
11. Sustaining Engineering (on orbit maintenance)
    * How to use the Memory Manager and Memory Dwell apps