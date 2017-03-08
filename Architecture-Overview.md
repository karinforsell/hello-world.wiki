## Introduction

This document describes the software architecture of Clayster Exchange. 

## References

|Type|Title|
|:---|:---|
|Internal|[Glossary]|
|External|[XEP-0347 Internet of Things - Discovery]|
|External|[XEP-0324 Internet of Things - Provisioning]|


## Architectural Representation

## Goals and Constraints

### Accepted for Current Release

**WE WILL** 
- Develop a high performance cross platform backend system with focus on Thing Registry and Provisioning, according to the functionality described in the XMPP protocol extensions [XEP-0347 Internet of Things - Discovery] and [XEP-0324 Internet of Things - Provisioning] (but without support for User Privileges desribed in XEP-0324).
- Develop a system that is easy to setup, operate and monitor. 
  
  > **Question:**
Do we ne need a GUI for this? If Yes, which are the requirements for such a tool? If No, are there any features that must be added/removed to the server in order to be able to easily setup, operate and monitor required features in the server?
- Develop REST API (and WebSocket API?) for third party to create Device owner portal and IoT Services without direct XMPP communication.
- Produce necessary documentation needed for Operators to setup, operate and monitor the required features of the system.
- Produce REST API (and WebSocket?) documentation.
- (Develop a Simple Mobile First Web Portal for a device owners?)
- (Deliver a Getting Started Kit for Developers and Operators in order to getting started with the system?)

**WE WILL NOT**
- Deliver a system that is depending on the old CMT in order to manager the server.
- (If we use the Clayster Server as the HTTP server), describe how to develop and load in other Clayster based modules in the Clayster server. We will simply document the features that are needed in order to setup, operate and monitor the system.


### Proposed for Future Releases

This section describes goals that are under discussion for future releases, but have NOT yet been reviewed and accepted for the current Release

|Stakeholder|Goal Decription|
|:---|:---| 
|Telia|The product can be a base platform for companies like Telia to be able to sell connectivity as a service.|
|Device Developers?|SDK for XMPP device developers?|


## Logical View
The logical view is concerned with the functionality that the system provides to end-users.


## Use Case View

## Process View

### Backend

### Frontend

## Deployment View

## Size and Performance

## Quality

[//]: # ( )

[Glossary]: </Clayster/clayster-exchange/wiki/glossary>

[XEP-0347 Internet of Things - Discovery]: <https://xmpp.org/extensions/xep-0347.html>

[XEP-0324 Internet of Things - Provisioning]: <https://xmpp.org/extensions/xep-0324.html>

[XEP-0326 Internet of Things - Concentrators]: <https://xmpp.org/extensions/xep-0326.html>


