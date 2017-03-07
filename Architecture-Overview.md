## Introduction

This document describes the software architecture of Clayster Exchange. 

## Architectural Representation

## Goals and Constraints

### Accepted for Current Release

**WE WILL** 
- Develop a high performance cross platform (Linux, Windows) backend system with focus on Thing Registry and Provisioning, according to the functionality described in the XMPP protocol extensions  [XEP 0347 - Discovery] and [XEP 0324 - Provisioning]
- It should be easy to setup, operate and monitor the system.
- REST API for third party to create Device owner portal and IoT Services without direct XMPP communication.
- Great documentation for Operators how to setup, operate and monitor the required features of the system.
- Great REST API and WebSocket documentation.
- ? Simple Mobile First Web Portal for a device owners to claim things and manage provisiong rules for its claimed things?
- Getting Started Kit for Developers and Operators in order to setup and playaround with the system.

**WE WILL NOT**
- Deliver a system that is depending on the old CMT in order to manager the server.
- (If we use the Clayster Server as the HTTP server) describe how to plug in other modules in the Clayster server. We will simply document the features that are needed in order to setup, operate and monitor the system


### Proposed for Future Releases

>Used to describe goals that are under discussion but have not yet been reviewed and accepted by the for the current Release

|Category|Goal Decription|
|---|---| 
||The product can be a base platform for companies like Telia to be able to sell connectivity as a service.|
||SDK for XMPP device developers.|


## Logical View
The logical view is concerned with the functionality that the system provides to end-users.

## Use Case View

## Process View

### Backend

### Frontend

## Deployment View

## Size and Performance


