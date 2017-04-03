XMPP IoT devices communicates over XMPP and this communication cannot be directly understood by an Azure IoT Hub. To be able to interact with XMPP IoT devices from Azure IoT Hub we will develop a **Field Gateway** application, called XMPP Azure IoT Gateway, using the Azure IoT Gateway SDK. The architecture of this application is described in this document.

## Introduction

A **Field Gateway** based on Azure IoT Gateway SDK consists of a **Main Program**, which creates the internal **Broker** infrastructure, and a set of **Modules**. 

![](https://docs.microsoft.com/sv-se/azure/includes/media/iot-hub-gateway-sdk-getstarted-selector/modules_2.png)

Each **Module** uses the **Broker** to communicate with other **Modules**. The **Modules** publish **Messages** to the **Broker** and then let the **Broker** route the **Messages** to the **Modules** connected to it. A **Message** consists of a set of key/value properties and content passed as a block of memory.

A typical scenario is that a **Module** receives a **Message**, performs some action on it, optionally transforms it into a new **Message**, and then publishes it for other **Modules** to process. Some **Modules** might only produce new **Messages** and never process incoming **Messages**. A chain of **Modules** creates a data processing pipeline with each **Module** performing a transformation on the data at one point in that pipeline.

![](https://docs.microsoft.com/sv-se/azure/includes/media/iot-hub-gateway-sdk-getstarted-selector/messages_1.png)

The SDK provides the **Gateway_CreateFromJson** function which allows developers to bootstrap a gateway from a JSON file, in which all modules are specified with paths and arguments. In the files one can also specify "links
" which is used by the **Broker** to know how it should direct the **Messages** in the chain of **Modules**.

A **Module** uses the **Broker_Publish** function to publish a **Message** to the **Broker**. The **Broker** delivers **Messages** to a **Module** by invoking a callback function. 

## XMPP Azure IoT Gateway

### .NET

The .NET version of the XMPP Azure IoT Gateway contains the following modules:

|Module Name|Description|
|:---|:---|
|Clayster.Azure.IoT.GatewayModules.Xmpp| A module that interfaces with a XMPP devices to receive readout data from the (sensor) device, and to control the (actuator) device.|
|Clayster.Azure.IoT.GatewayModules.MessagesFromCloud|  A module that translates the JSON messages coming from the cloud into instructions for the Clayster.Azure.XmppGatewayModule module.
|Clayster.Azure.IoT.GatewayModules.IdentityMapping| An identity mapping module that translates between XMPP communication device identities and Azure IoT Hub device identities. If the device is a XMPP device (and not a device bind a concentrator) the XMPP communication device identities corresponds to the JID of the device. If the device is behind a concentrator, the XMPP communication device identities are the JID of the concentrator, NodeId of the device and optionally SourceId and CacheType of the device.
|Clayster.Azure.IoT.GatewayModules.Logger|A logger module that logs all gateway messages to a local file.
|IoTHubModule|An IoT Hub module that uploads data to an Azure IoT hub and receives device commands from an Azure IoT hub.
|Clayster.Azure.IoT.GatewayModules.SimulatedXmppDecice|A module that simulates an XMPP device. This module can be used for  test purposes.

When building modules for the XMPP Azure IoT Gateway to run under .NET, note that

- All modules for an Azure IoT Gateway that should run under .NET should implement the interface **IGatewayModule** (which defines **Create**, **Destroy** and **Receive**). The modules may also implement the **IGatewayModuleStart** interface (which defines **Start**). These interfaces are defined in the Azure Iot Gateway SDK.
- The implementation will also use the .NET classes **Message** and **Broker** 
- The SDK also provides the **Gateway_CreateFromJson** function which allows developers to bootstrap a gateway from a JSON file, in which all **Modules** are specified with paths, arguments etc. In the JSON file one can also specify "links " which is used by the **Broker** to know how it should direct the **Messages** in the chain of **Modules**.
- A **Module** uses the **Broker_Publish** function to publish a Message to the Broker. The **Broker** delivers **Messages** to a **Module** by invoking a callback function.






