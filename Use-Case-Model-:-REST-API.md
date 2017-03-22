The Thing Owner REST API defines an API to perform operations on behalf of a Thing owner account. Typical operations are 

- to claim [ownership](#thing-ownership) of [Things](#things) 
- to take actions on how to handle "new" requests from external parties trying to communicate, read or control any of the owned Things, and 
- configure rules on multiple levels, that determine which external party that can do what with the Things that belongs to the Thing Owner.

The Thing Owner REST API resources are divided into the the following groups:

| Resource | Description |
|:---|:---|
|[Accounts](#accounts) |The [Accounts](#accounts) resources can be used to view and update the current Thing owner account, and to create a new Thing owner account for a new user.|
|[Account Events](#account-events) | The [Account Events](#account-events) resources can be used to manage account events for the current account. Account event objects are created in the server when a Thing is claimed, and when the server receives a “new” ``<isfriend>``, ``<canRead>`` or ``<canControl>`` request from the Thing, intitiated by a requesting external party, see [external reader](#external-readers), [external device](#external-device) and/or [external service](#external-service) below.|
|[External Readers](#external-readers) | The [External Readers](#external-readers) resources can be used to manage access rules for external readers (identified by JID) that have been trying to read or control any of your Things. This resources lets you apply the same rules for a specific readers for multiple Things at once, e.g. always deny a specific JID to read any of you Things.| 
|[External Devices](#external-devices)|The [External Devices](#external-devices) resources can be used to manage access rules for external devices (identified by certificate) that have been trying to read or control any of your Things. This resources lets you apply the same rules for a specific devices for multiple Things at once, e.g. always deny a specific device to read any of you Things.| 
|[External Services](#external-services)|The [External Services](#external-services) resources can be used to manage access rules for external services (identified by certificate) that have been trying to read or control any of your Things. This resources lets you apply the same rules for a specific service for multiple Things at once, e.g. always deny a specific service to read any of you Things.|
|[Things](#things)| The [Things](#things) resources can be used to manage Things owned by the current account. Things can be any device, sensor, actuator etc. that can have an Internet connection. |
|[Things Details](#thing-details)|The [Things Details](#thing-details) resources can be used to get detailed information about a Thing owned by the current account, such as control and read rules for the thing.
|[Things Friend Rules](#thing-friend-rules)|The [Things Friend Rules](#thing-friend-rules) resources can be used to manage friend rules for Things owned by the current account. |
|[Things Readout](#thing-readout)|The [Things Readout](#thing-readout) resources can be used to request a readout from a Thing owned by the current account.|
|[Things Ownership](#thing-ownership)|The [Things Ownership](#thing-ownership) resources can be used to handle ownership of Things for the current account.|
|[Registration Devices](#registration-devices)|The [Registration Devices](#registration-devices) resources can be used to handle registration devices for the current account. A registration device is like a Thing owner XMPP representative (identified by its JID) and will allow the owner to access and control access rights for all Things that are claimed by this JID. |



## Authentication

In order to make API calls against the Thing Owner REST API one must specify a token in the **HTTP Request Header** using the ``Bearer`` authentication scheme

```
Authorization: Bearer <token>
```

There are two alternatives to get an access token to be used in API calls: 

- [request access token using email and password](#request-access-token-using-email-and-password) and
- [request access token using TeliaEID](#request-access-token-using-teliaeid)

> **Note:**
> When [adding new account](#add-account), and when [resetting the password](#send-password-request-mail), one must not specify the header above. 

### Request access token using email and password

When requesting an access token using email and password, the email and password correspond to the credentials for an Account defined on the server. Simply said, in order to make API calls on behalf of a Thing owner Account, an Account must first have been created. How an account can be created using the REST API, is described in the [Add Account](#accounts---add-account) section. 
 
To request an access token using email and passowrd, the client sends 

```
GET <serverUrl>/exchangetoken
```

with the HTTP request header

```
Authorization: Basic <base64encoded-email-password-string>
```

to the server. The Authorization headers tells that Basic Authentication will be used in the request. When using Basic Authentication, the credentials are submitted as a base64 encoded version of a string created in the format ``<email>:<password>``.

The server then validates the credentials, and if the credentials are valid (i.e. corresponds to a defined Account on the server), the server creates a **JSON Web Token** and returns the token the in the HTTP response body. The client then saves the token in local storage, to use is subsequent requests (as long as the token is not expired).


### Request access token using TeliaEID

// TODO



## Summary of Resources

### Accounts

The [Accounts](#accounts) resources can be used to view and update the current Thing owner account, and to create a new Thing owner account for a new user.

Resource URI|Resource Name
:---|:---
[GET accounts](#accounts---get-current-account)|Get current account
[POST accounts](#accounts---add-account)|Add account
[PUT accounts](#accounts---update-current-account)|Update current account
[POST accounts/{UserId}/passwordresetmail](#accounts---send-password-reset-mail)|Send password reset mail


### Account Events

The [Account Events](#account-events) resources can be used to manage account events for the current account. Account event objects are created in the server when a Thing is claimed, and when the server receives a “new” ``<isfriend>``, ``<canRead>`` or ``<canControl>`` request from the Thing, intitiated by a requesting external party, see [external reader](#external-readers), [external device](#external-device) and/or [external service](#external-service) below.

There are 6 different account event types that can be raised (see ``eventType`` field in the [AccountEvent](#accountevent) object):

- ``"friendshipRequest"`` - Raised after "new" ``<isFriend>`` request
- ``"thingClaimed"`` - Raised after a new Thing has been claimed
- ``"newNodeToRead"`` - Raised  after "new" ``<canRead>`` request
- ``"certificateInvalidRead"`` - Raised if an invalid certificate is used in a ``<canRead>`` request 
- ``"newNodeToControl"`` - Raised  after "new" ``<canControl>`` request
- ``"certificateInvalidatedControl"`` - Raised if an invalid certificate is used in a ``<canControl>`` request 

Resource URI|Resource Name
:---|:---
[GET accountevents](#account-events---get-all-account-events)|Gets all account events
[GET accountevents/old](#aaccount-events---get-all-account-events-ungrouped)|Gets all account events ungrouped
[PUT accountevents/acknowledge](#account-events---acknowledge-account-events)|Acknowledge account events
[PUT accountevents/{EventId}/friendships/{Action}](#account-events---take-action-on-account-event-for-friendship)|Take action on account event for friendship 
[PUT accountevents/{EventId}/invalidcertificates/{Accept}](#account-events---take-action-on-account-event-for-invalid-certificate)|Take action on account event for invalid certificate
[PUT accountevents/devicerules/{TokenId}/{Action}](#account-events---take-action-on-account-events-for-external-device)|Take action on account events for external device
[PUT accountevents/readerrules/{Jid}/{Action}](#account-events---take-action-on-account-events-for-external-reader)|Take action on  account events for external reader|
[PUT accountevents/servicerules/{TokenId}/{Action}](#account-events---take-action-on-account-events-for-external-service)|Take action on account events for external service

### External Readers

The [External Readers](#external-readers) resources can be used to manage access rules for external readers (identified by JID) that have been trying to read or control any of your Things. This resources lets you apply the same rules for a specific readers for multiple Things at once, e.g. always deny a specific JID to read any of you Things. 

Resource URI|Description
:---|:---
[GET readers](#external-readers---get-all-external-readers)|Get all external readers
[GET readers/{Jid}](#external-readers---get-external-reader)|Get external reader
[DELETE readers/{Jid}](#external-readers---delete-external-reader)|Delete external reader
[PUT readers/{Jid}/blocked/{Blocked}](#external-readers---update-block-rules-for-external-reader)|Update block rules for external reader
[PUT readers/{Jid}/controlrules/{Action}](#external-readers---update-control-rules-for-external-reader)|Update control rules for external reader
[PUT readers/{Jid}/readrules/{Action}](#external-readers---update-read-rules-for-external-reader)|Update read rules for external reader


### External Devices

The [External Devices](#external-devices) resources can be used to manage access rules for external devices (identified by certificate) that have been trying to read or control any of your Things. This resources lets you apply the same rules for a specific devices for multiple Things at once, e.g. always deny a specific device to read any of you Things. 

Resource URI|Description
:---|:---
[GET devices](#external-devices---get-all-external-devices)|Get all external devices
[GET devices/{DeviceId}](#external-devices---get-external-device)|Get external device
[DELETE devices/{DeviceId}](#external-devices---delete-external-device)|Delete external device
[PUT devices/{DeviceId}/blocked/{Blocked}](#external-devices---update-block-rules-for-external-device)|Update block rules for external device
[PUT devices/{DeviceId}/controlrules/{Action}](#external-devices---update-control-rules-for-external-device)|Update control rules for external device
[PUT devices/{DeviceId}/readrules/{Action}](#external-devices---update-read-rules-for-external-device)|Update read rules for external device

### External Services

The [External Services](#external-services) resources can be used to manage access rules for external services (identified by certificate) that have been trying to read or control any of your Things. This resources lets you apply the same rules for a specific service for multiple Things at once, e.g. always deny a specific service to read any of you Things. 

Resource URI|Resource Name
:---|:---
[GET services](#external-services---get-all-external-services)|Get all external services 
[GET services/{ServiceId}](#external-services---get-external-service)|Get external service
[DELETE services/{ServiceId}](#external-services---delete-external-service)|Delete external service
[PUT services/{ServiceId}/blocked/{Blocked}](#external-services---update-block-rules-for-external-service)|Update block rules for external service
[PUT services/{ServiceId}/controlrules/{Action}/{UserId?}](#external-services---update-control-rules-for-external-service)|Update control rules for external service
[PUT services/{ServiceId}/readrules/{Action}/{UserId?}](#external-services---update-read-rules-for-external-service)|Update read rules for external service

### Things

The [Things](#things) resources can be used to manage Things owned by the current account. Things can be any device, sensor, actuator etc. that can have an Internet connection. 

Resource URI|Description
:---|:---
[GET things](#things---get-all-things)|Get all Things
[GET things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#things---get-thing)|Get Thing
[GET things/{Jid}/online](#things---get-online-status-for-thing)|Get online status for Thing
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache](#things---clear-cache-in-thing)|Clear cache in Thing
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/rules](#things---reset-rules)|Reset ruless
[PUT things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#things---update-thing)|Update Thing
[PUT things/{ThingId}/controlrules](#things---update-control-rules-for-thing)|Update control rules for Thing
[PUT things/{ThingId}/readrules](#things---update-read-rules-for-thing)|Update read rules for Thing


### Thing Details

The [Things Details](#thing-details) resources can be used to get detailed information about a Thing owned by the current account, such as control and read rules for the thing.

Resource URI|Description
:---|:---
[GET thingdetails/{Id}](#thing-details---get-thing-details)|Get Thing details
[GET thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}](#thing-details---get-thing-details-2)|Get Thing details 2


### Thing Friend Rules

The [Things Friend Rules](#thing-friend-rules) resources can be used to manage friend rules for Things owned by the current account.

Resource URI|Description
:---|:---
[GET things/{Jid}/friends](#thing-friend-rules---get-all-friend-rules-for-thing)|Get all friend rules for Thing
[GET things/{Jid}/friends/{ApplicantJid}](#thing-friend-rules---get-friend-rule-for-thing)|Get friend rule for Thing
[POST things/{Jid}/friends](#thing-friend-rules---add-friend-rule-for-thing)|Add friend rule for Thing
[PUT things/{Jid}/friends/{ApplicantJid}](#thing-friend-rules---add-friend-for-thing)|Add friend for Thing
[DELETE things/{Jid}/friends/{ApplicantJid}](#thing-friend-rules---delete-friend-rule-for-thing)|Delete friend rule for Thing

> Do we need the last resource "Add friend for Thing"? Isn't it enogh with "Add friend rule for Thing" 

### Thing Readout

The [Things Readout](#thing-readout) resources can be used to request a readout from a Thing owned by the current account.

Resource URI|Description
:---|:---
[GET thingreadout/{Jid}/{NodeId}/{SourceId}/{CacheType}](#thing-readout---request-thing-readout)|Request Thing readout

### Thing Ownership

The [Things Ownership](#thing-ownership) resources can be used to handle ownership of Things for the current account.

Resource URI|Description
:---|:---
[POST claim/{AddUserInfo?}](#ownership-claim-ownership-of-thing)|Claim ownership of Thing
[POST mine](#ownership-mine)|Claim ownership of Thing
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#ownership-disown-thing)|Disown thing

### Registration Devices

The [Registration Devices](#registration-devices) resources can be used to handle registration devices for the current account. A registration device is like a Thing owner XMPP representative (identified by its JID) and will allow the owner to access and control access rights for all Things that are claimed by this JID. There is a two-request process for a user to add a device as a registration device: the user must first send a [add registration device request](#add-userinfo) by specifing JID and Name for the registration unit. When the system recives this request, it sends an XMPP message containing a pin code to the registration unit. In the last step, the user sends a [validate registration unit request](#post-registrationdevicesjidpin) with the correct PIN code to the system. 

Resource URI|Resource Name
:---|:---
[GET userinfos](#registration-devices---get-all-registration-devices)|Get all registration devices
[POST userinfos](#registration-devices---add-registration-device)|Add registration device
[POST userinfos/{Jid}/pin](#registration---devices-validate-registration-device)|Validate registration device
[PUT userinfos/{Jid}](#registration-devices---update-registration-device)|Update registration device
[DELETE userinfos/{Jid}](#registration-devices---delete-registration-device)|Delete registration device
## Resources

### Accounts - Get current account

```
GET accounts
```

#### Description
Get an [AccountStub](#accountstub) object containing information about the current account.

#### Request Parameters
No parameters.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[AccountStub](#accountstub)|Success

> Back to [Accounts](#accounts)

***

### Accounts - Add account

```
POST accounts
```

#### Description
Add a new account by submitting an [AccountStub](#accountstub) query parameter with information about the account to add.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
NewAccount|[AccountStub](#accountstub)|Query|Yes|The account properties.

#### Responses

*Case 1 - Server is configured to validate email address*

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|Empty| Success - The validation email was send to the user
|503| Service Unavailable|Empty| Error - The server could not send validation email

*Case 2 - Server is configured to not validate email address*

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|201| Created|Empty| Success - The accunt was created

> Back to [Accounts](#accounts)

***

###  Accounts - Update current account

```
PUT accounts
```

#### Description
Update the current account by submitting an [AccountStub](#accountstub) query parameter with the properties to update. 

> **Note**
>  The email address is used as the user name and will not be updated.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
UpdatedAccount|[AccountStub](#AccountStub)|Query|Yes|New account properties.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [Accounts](#accounts)

***

###  Accounts - Send password reset mail

```
POST accounts/{AccountId}/passwordresetmail
```

#### Description
Send a mail containing a link to reset the password for an account.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
AccountId|string|Path|Yes|The ID of the account

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content| Success


> Back to [Accounts](#accounts)

***

### Account Events - Get all account events

```
GET /accountevents
```

#### Description

Gets an [AccountEvents](#accountevents) object for the account, containg information about all new account events.

#### Request Parameters
No parameters.

#### Responses

|Code|Status|Body|Description
|:---|:---|:---|:---|
|200|OK|[AccountEvents](#accountevents)|Success

> Back to [Account Events](#account-events)

***

### Account Events - Get all account events ungrouped

```
GET accountevents/old
```

> TODO Change name to ungrouped?
> 
#### Description
Gets and array of [AccountEvent](#accountevent) containing all account events for the account.

#### Request Parameters
No parameters.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[AccountEvent](#accountevent)[]|Success

> Back to [Account Events](#account-events)

***

### Account Events - Acknowledge account events

```
PUT accountevents/acknowledge
```

#### Description
Acknowledge a number of account events without any action.

#### Request Parameters

Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
``EventIds``|number[]|Query|Yes|The ID:s of the [AccountEvents](AccountEvent) to acknowledge.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No Content|Success

> Back to [Account Events](#account-events)

***

### Account Events - Take action on account event for friendship

```
PUT accountevents/{EventId}/friendships/{Action}
```

#### Description

Allow or deny new connections.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
EventId|number|Path|Yes|The AccountEvent id.
Action|string|Path|Yes|Action to perform on the friendship request event. Valid values: ``"allowconnection"``, ``"allowallconnections"``, ``"denyconnection"``, ``"denyallconnections"``

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No-Content|Success

> Back to [Account Events](#account-events)

***

### Account Events - Take action on account event for invalid certificate

```
PUT accountevents/{EventId}/invalidcertificates/{Accept}
```

#### Description
Perform an action for a control request from a client.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
EventId|Path|number|Yes|The AccountEvent id.
Accept|Path|boolean|Yes|If invalid certificates should be accepted or not.

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No-Content|Success

> Back to [Account Events](#account-events)

***

### Account Events - Take action on account events for external device

```
PUT accountevents/devicerules/{TokenId}/{Action}
```
#### Description

Perform an action for a device request.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
TokenId|number|Query|Yes|TokenId for certificate based actions.
Action|string|Path|Yes|The device rules action to take. Valid values: ``"deviceallowall"``, ``"devicedenyall"``, ``"deviceblock"``

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No Content|Success

> Back to [Account Events](#account-events)

***

### Account Events - Take action on account events for external reader

```
PUT accountevents/readerrules/{Jid}/{Action}
```

#### Description
Perform an action for a reader request.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the external reader
Action|string|Path|Yes|The service rules action to take. Valid values: ``"readerallowall"``, ``"readerdenyall"``, ``"readerblock"``

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No Content|Success

> Back to [Account Events](#account-events)

***

### Account Events - Take action on account events for external service

```
PUT accountevents/servicerules/{TokenId}/{Action}
```

#### Description
Perform an action for a service request.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
TokenId|number|Path|Yes|TokenId for certificate based actions.
Action|string|Path|Yes|The service rules action to take. Valid values: ``"serviceallowall"``, ``"servicedenyall"``, ``"serviceblock"``, ``"serviceallowusers"``, ``"servicedenyusers"``

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No Content|Success

> Back to [Account Events](#account-events)

### External Readers - Get all external readers

```
GET readers
```

#### Description

Get all external readers (identified by JID) that have read or control rules defined for any of your Things. 

#### Request Parameters

No parameters.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[Reader](#reader)[]|Success

> Back to [External Readers](#external-readers)

***

### External Readers - Get external reader

```
GET readers/{Jid}
```
#### Description
Get all external readers (identified by JID) that have read or control rules defined for any of your Things. 

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the external reader.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[Reader](#reader)|Success

> Back to [External Readers](#external-readers)

***

### External Readers - Delete external reader

```
DELETE readers/{Jid}
```

#### Description
Delete an external reader that have read or control rules defined for any of your Things. This will also delete all rules that are defined for this externalreader.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID (XMPP Address) of the external reader.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [External Readers](#external-readers)

***

###  External Readers - Update block rules for external reader

```
PUT readers/{Jid}/blocked/{Blocked}
```

#### Description
Set if a reader should be blocked or not.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Required|The JID of the external reader
Blocked|boolean|Required|If the reader should be blocked or not.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [External Readers](#external-readers)

***

### External Readers - Update control rules for external reader

```
PUT readers/{Jid}/controlrules/{Action}
```

#### Description
Set control rules for things in a reader.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the external reader
Action|string|Path|Yes|The control rules action to take. Valid values: ``"readerallowall"``, ``"readerdenyall"``, ``"readerallowthings"``, ``"readerdenythings"``
ThingIds|number[]|Query|No|The reader can control these things.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accept|No content|Success

> Back to [External Readers](#external-readers)

***

### External Readers - Update read rules for external reader

```
PUT readers/{Jid}/readrules/{Action}
```
Set read rules for things in a reader.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the external reader
Action|string|Path|Yes|The read rules action to take. Valid values: ``"readerallowall"``, ``"readerdenyall"``, ``"readerallowthings"``, ``"readerdenythings"``
ThingIds|number[]|Query|No|The reader can read these things.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accept|No content|Success

> Back to [External Readers](#external-readers)

***

### External Devices - Get all external devices

```
GET devices
```

#### Description
Get all external devices that belong to the account.

#### Request Parameters
No parameters.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[Device](#device)[]|Success

> Back to [External Devices](#external-devices)

***

### External Devices - Get external device 

```
GET devices/{DeviceId}
```

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
DeviceId|number|Path|Yes|The JID of the device

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[Device](#device)|Success

> Back to [External Devices](#external-devices)

***

### External Devices - Delete external device

```
DELETE devices/{DeviceId}
```

#### Description
Delete a device that belong to the account.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
DeviceId|number|Path|Yes|The JID of the external device.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK |No content| Success

> Back to [External Devices](#external-devices)

***

### External Devices - Update block rules for external device

```
PUT devices/{DeviceId}/blocked/{Blocked}
```

#### Description
Set if a device should be blocked or not.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
DeviceId|number|Path|Yes|The ID of the external device
Blocked|boolean|Path|Yes|If the device should be blocked or not.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [External Devices](#external-devices)

***

### External Devices - Update control rules for external device

```
PUT devices/{DeviceId}/controlrules/{Action}
```

#### Description

Set control rules for things in a device.

#### Request Parameters

Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
DeviceId|number|Path|Yes|The ID of the external device
Action|string|Path|Yes|The control rules action to take. Valid values: ``"deviceallowall"``, ``"devicedenyall"``, ``"deviceallowthings"``, ``"devicedenythings"``, ``"devicenullall"``, ``"nullthings"``
ThingIds|number[]|Query|No|The device can control these things.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [External Devices](#external-devices)

***

### External Devices - Update read rules for external device

```
PUT devices/{DeviceId}/readrules/{Action}
```

#### Description

Set read rules for things in a device.

#### Request Parameters

Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
DeviceId|number|Path|Yes|The ID of the Device
Action|string|Path|Yes|The read rules action to take. Valid values: ``"deviceallowall"``, ``"devicedenyall"``, ``"deviceallowthings"``,``"devicedenythings"``, ``"devicenullall"``, ``"nullthings"``
ThingIds|number[]|Query|No|The device can read these things.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [External Devices](#external-devices)

***

### External Services - Get all external services

```
GET services
```

#### Description

Get all external services that have read or control rules defined for any of your Things. 

#### Request Parameters

No parameters.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[Service](#service)[]|Success

> Back to [External Services](#external-services)

***

### External Services - Get external service

```
GET services/{ServiceId}
```

#### Description

Get an external service that has read or control rules defined for any of your Things. 

#### Request Parameters

Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
ServiceId|number|Path|Yes|The ID of the external service

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[Service](#service)|Success

> Back to [External Services](#external-services)

***

### External Services - Delete external service

```
DELETE services/{ServiceId}
```

#### Description

Delete an external service that have read or control rules defined for any of your Things. This will also delete all rules that are defined for this external service.

#### Request Parameters

Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
ServiceId|number|Path|Yes|The ID of the external service.

> TODO check Service ID description

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [External Services](#external-services)

***

###  External Services - Update block rules for external service

```
PUT services/{ServiceId}/blocked/{Blocked}
```

#### Description
Set if a service should be blocked or not.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
ServiceId|number|Path|Yes|The ID of the external service
Blocked|boolean|Path|Yes|If the service should be blocked or not.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [External Services](#external-services)

***

### External Services - Update control rules for external service

```
PUT services/{ServiceId}/controlrules/{Action}/{UserId?}
```

#### Description
Set control rules for things in a service.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
ServiceId|number|Path|Yes|The ID of the external service
Action|string|Path|Yes|The control rules action to take. Valid values: ``"serviceallowall"``, ``"servicedenyall"``, ``"serviceallowthings"``, ``"servicedenythings"``, ``"servicenullall"``, ``"servicenullthings"``
UserId|string|Path|No|Set rule on a specific user.
ThingIds|number[]|Query|No|The service can control these things.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [External Services](#external-services)

***

### External Services - Update read rules for external service

```
PUT services/{ServiceId}/readrules/{Action}/{UserId?}
```

#### Description
Set read rules for things in a service.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
ServiceId|number|Path|Yes|The ID of the external service
Action|string|Path|Yes|The read rules action to take. Valid values: ``"serviceallowall"``, ``"servicedenyall"``, ``"serviceallowthings"``, ``"servicedenythings"``, ``"servicenullall"``, ``"servicenullthings"``
UserId|string|Path|No|Set rule on  a specific user.
ThingIds|number[]|Query|No|The reader can read these things.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [External Services](#external-services)

****

### Things - Get all Things

```
GET things
```

#### Description
Get all Things that belong to the account.

#### Request Parameters
No Request Parameters.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[Thing](#thing)[]|Success

> Back to [Things](#things)

***

### Things - Get Thing

```
GET things/{Jid}/{NodeId}/{SourceId}/{CacheType}
```

#### Description
Get a Thing that belongs to the account.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
NodeId|string|Path|No|The Node ID of the Thing (if the Thing is behind a concentrator)
SourceId|string|Path|No|The Source ID of the Thing (if the Thing is behind a concentrator)
CacheType|string|Path|No|The CacheType of the Thing (if the Thing is behind a concentrator)

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[Thing](#thing)|Success

> Back to [Things](#things)

***

### Things - Get online status for Thing

```
GET things/{Jid}/online
```

#### Description
Gets if a Thing is online or not.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|boolean|Success

> Back to [Things](#things)

***

### Things - Update Thing

```
PUT things/{Jid}/{NodeId}/{SourceId}/{CacheType}
```

#### Description
Update a Thing that belongs to the account.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
ThingStub|[ThingStub](#thingstub)|Query|Yes|The new proprties of the Thing.
NodeId|string|Path|No|The Node ID of the Thing (if the Thing is behind a concentrator)
SourceId|string|Path|No|The Source ID of the Thing (if the Thing is behind a concentrator)
CacheType|string|Path|No|The CacheType of the Thing (if the Thing is behind a concentrator)

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [Things](#things)

***

### Things - Clear Cache in Thing

```
DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache
```

#### Description
Clear the cache in a Thing.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
NodeId|string|Path|No|The Node ID of the Thing (if the Thing is behind a concentrator)
SourceId|string|Path|No|The Source ID of the Thing (if the Thing is behind a concentrator)
CacheType|string|Path|No|The CacheType ID of the Thing (if the Thing is behind a concentrator)

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [Things](#things)

***

### Things - Reset Rules

```
DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/rules
```

#### Description
Reset all freindships, readout rules and config rules for a Thing.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
NodeId|string|Path|No|The Node ID of the Thing (if the Thing is behind a concentrator)
SourceId|string|Path|No|The Source ID of the Thing (if the Thing is behind a concentrator)
CacheType|string|Path|No|The CacheType of the Thing (if the Thing is behind a concentrator)

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|boolean|Success

> Back to [Things](#things)

***

### Things - Disown Thing

```
DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}
```

#### Description
Disown a Thing

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
NodeId|string|Path|No|The Node ID of the Thing (if the Thing is behind a concentrator)
SourceId|string|Path|No|The Source ID of the Thing (if the Thing is behind a concentrator)
CacheType|string|Path|No|The CacheType of the Thing (if the Thing is behind a concentrator)
Force|boolean|Query|No|Force disown even if the Thing is offline.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|boolean|Success - The boolean in the body tells if the Thing was successfully disowned.

> TODO place booolean in body ?
...
> Back to [Things](#things)

***

### Things - Delete Thing

```
DELETE things/{Jid}/debug
```

#### Description
Remove a Thing

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Query|Yes|The JID of the Thing

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|boolean|Success - The boolean in the body ...

>TODO Add description to body
...

> Back to [Things](#things)

***

### Things - Update control rules for Thing

```
PUT things/{ThingId}/controlrules
```

#### Description
Update control rules for the Thing

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
ThingId|number|Path|Yes|The ID of the Thing
ControlRules|[ControlRules](#control-rules)|Query|Yes|

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Things](#things)

***

### Things - Update read rules for Thing

```
PUT things/{ThingId}/readrules
```

#### Description
Update read rules for the Thing

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
ThingId|number|Path|Yes|The ID of the Thing
ReadRules|[ReadRules](#readrules)|Query|Yes|

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Things](#things)

***

### Thing Details - Get Thing details

```
GET thingdetails/{Id}
```

#### Description
Get details about a Thing that belongs to the account.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Id|number|Path|Yes|The Thing ID

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[ThingDetails](#thingdetails)|Success

> Back to [Thing Details](#thing-details)
 
***

### Thing Details - Get Thing details 2

```
GET thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}
```

#### Description
Get details about a Thing that belongs to the account.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
NodeId|string|Path|No|The Node ID of the Thing (if the Thing is behind a concentrator)
SourceId|string|Path|No|The Source ID of the Thing (if the Thing is behind a concentrator)
CacheType|string|Path|No|The CacheType of the Thing (if the Thing is behind a concentrator)

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[ThingDetails](#thingdetails)|Success

> Back to [Thing Details](#thing-details)

***

### Thing Friend Rules - Get all friend rules for Thing

```
GET things/{Jid}/friends
```

#### Description
Get all friend rules for the Thing

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[IsFriend](#isfriend)[]|Success

> Back to [Thing Friend Rules](#thing-friend-rules)

***

### Thing Friend Rules - Get friend rule for Thing

```
GET things/{Jid}/friends/{ApplicantJid}
```

#### Description
Get a specific friend rule for the Thing

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing
ApplicantJid|string|Path|Yes|The JID of the applicant to add

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|[IsFriend](#isfriend)|Success

> Back to [Thing Friend Rules](#thing-friend-rules)

***

### Thing Friend Rules - Add friend for Thing 

```
POST things/{Jid}/friends
```

#### Description
Add a friend for a Thing.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing
ApplicantJid|string|Query|Yes|The JID of the applicant to add.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Thing Friend Rules](#thing-friend-rules)

### Thing Friend Rules - Add friend rule for Thing 

```
PUT things/{Jid}/friends/{ApplicantJid}
```

#### Description
Add a friend rule for a Thing.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing
ApplicantJid|string|Query|Yes|The JID of the applicant to add.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Thing Friend Rules](#thing-friend-rules)

***

### Thing Friend Rules - Delete friend rule for Thing 

```
DELETE things/{Jid}/friends/{ApplicantJid}
```

#### Description
Delete a friend rule from a Thing.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing
ApplicantJid|Path|string|Yes|The JID of the applicant to remove.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [Thing Friend Rules](#thing-friend-rules)

***

### Thing Friend rules - Update friend rule

```
PUT things/{Jid}/friends/{ApplicantJid}
```

#### Description
Set friend status.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing
ApplicantJid|string|Path|Yes|The JID of the applicant to set status on.
Status|boolean|Query|Yes|If friend reguest should be allowed or denied.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [Thing Friend Rules](#thing-friend-rules)

***

### Thing Readout - Request Thing readout

```
GET thingreadout/{Jid}/{NodeId}/{SourceId}/{CacheType}
```

#### Description
Read fields from a Thing.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
NodeId|string|Path|No|The Node ID of the Thing (if the Thing is behind a concentrator)
SourceId|string|Path|No|The Source ID of the Thing (if the Thing is behind a concentrator)
CacheType|string|Path|No|The CacheType of the Thing (if the Thing is behind a concentrator)
MomentaryValues|boolean|Query|No|If Momentary meter values should be read
PeakValues|boolean|Query|No|If Peak values should be read
StatusValues|boolean|Query|No|If Status information should be read
Computed|boolean|Query|No|If Computed values should be read
Identity|boolean|Query|No|If Identity parameters should be read
HistoricalValuesSecond|boolean|Query|No|If Historical values per second should be read
HistoricalValuesMinute|boolean|Query|No|If Historical values per minute should be read
HistoricalValuesHour|boolean|Query|No|If Historical values per hour should be read
HistoricalValuesDay|boolean|Query|No|If Historical values per day should be read
HistoricalValuesWeek|boolean|Query|No|If Historical values per week should be read
HistoricalValuesMonth|boolean|Query|No|If Historical values per month should be read
HistoricalValuesQuarter|boolean|Query|No|If Historical values per quarter should be read
HistoricalValuesYear|boolean|Query|No|If Historical values per year should be read
HistoricalValuesOther|boolean|Query|No|If Historical values per other time base should be read

#### Responses

> TODO Describe Async 

...

> Back to [Thing Readout](#thing-readout)

***

***

### Thing Ownership - Claim ownership of Thing

```
POST claim/{AddUserInfo?}
```

#### Description
Claim ownership of a Thing.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
AddUserInfo|boolean|Path|No|If a UserInfo object should be added to the account or not.
Tags|[TagStub](#tagstub)[]|Query|Yes|The meta tags needed to claim the Thing.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Ownership](#ownership)

***

###  Thing Ownership - Mine

```
POST mine
```
Claim ownership of a Thing.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
SerialNumber|string|Query|No|The registred serial number of the Thing
Key|string|Query|No|The registred key of the Thing
Manufacturer|string|Query|No|The registred manufacturer of the Thing
Model|string|Query|No|The registred model of the Thing
Version|number|Query|No|The registred version of the Thing

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Ownership](#ownership)

***

### Thing Ownership - Disown Thing

```
POST things/tags/{Jid}/{NodeId}/{SourceId}/{CacheType}/{TagType}/{TagName}/{TagValue}
```

#### Description
Disown a Thing

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
TagType|string|Path|Yes|
TagName|string|Path|Yes|
TagValue|string|Path|Yes|
NodeId|string|Path|No|The Node ID of the Thing (if the Thing is behind a concentrator)
SourceId|string|Path|No|The Source ID of the Thing (if the Thing is behind a concentrator)
CacheType|string|Path|No|The CacheType ID of the Thing (if the Thing is behind a concentrator)

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Ownership](#ownership)

***

### Registration Devices - Get all registration devices

```
GET userinfos
```

#### Description
Get a list of [UserInfoStub](#userinfostub) objects, representing all registration devices for the current account.

#### Request Parameters
No parameters.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK| [UserInfoStub](#userinfostub)[] |Success

> Back to [Registration Devices](#registration-devices)

***

### Registration Devices - Add registration device

```
POST userinfos
```

#### Description
Add a registration device to an account.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
UserInfoStub|[UserInfoStub](#userinfostub)|Query|Yes|Registration device to add.

#### Responses

|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Registration Devices](#registration-devices)

***

### Registration Devices - Validate registration device

```
POST userinfos/{Jid}/pin
```

#### Description
Validate a registration device with a PIN code.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the registration device.
Pin|number|Query|Yes|The PIN code to verify the device with.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|202| Accepted|No content|Success

> Back to [Registration Devices](#registration-devices)

***

### Registration Devices - Update registration device

```
PUT userinfos/{Jid}
```

#### Description
Update a registration device.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the registration device.
Name|string|Query|No|The new name of the registration device.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content| Success

> TODO Check result code for PUT

...

> Back to [Registration Devices](#registration-devices)

***

### Registration Devices - Delete registration device

```
DELETE userinfos/{Jid}
```
#### Description
Delete a registration device.

#### Request Parameters
Name|Type|Style|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID of the registration device.

#### Responses
|Code|Status|Body|Description|
|:---|:---|:---|:---|
|200| OK|No content|Success

> Back to [Registration Devices](#registration-devices)


## Object Definitions

| Name | Description |
|:---|:---|
|[AccontEvent](#accountevent)|This object represents a single account event that is raised for any of the Things owned by the current Account.|
|[AccontEvents](#accountevents)|This object holds information about multiple account events that has occurred for Things owned by the current Account. Events caused by `friendRequests` and `claim` events are each grouped in separate arrays. Events caused by "new" read or control requests are grouped by the requesting party ``jidRequests``, ``serviceRequests``, ``deviceRequests`` and ``userRequests``.
|[AccontStub](#accountstub)|This object represents a user account.|
|[AllowServiceUser](#allowserviceuser)|
|[CertificateExceptionStub](#certificateexceptionstub)|This object represents a certificate exception. |
|[ControlRules](#controlrules)|This object |
|[ControlRuleStub](#controlrulestub)|This object represents a control rule in the tree of control rules. 
|[Device](#device)|
|[JidRequests](#jidrequests)|This objects holds information about ``newNodeToRead`` and ``newNodeToControl`` account events raised after Thing receives "new" read and control requests from party with a specified JID. This object is used in the [AccountEvents](#accountevents) object.
|[ObjectAllow](#objectallow)|
|[Reader](#reader)|
|[ReadRules](#readrules)|This object holds control rules grouped by external devices, external services and external readers
|[ReadRuleStub](#readrulestub)|This object represents a single read rule.|
|[Service](#service)|
|[TagStub](#tagstub)|This object represents a single tag |
|[Thing](#thing)|This object represents a Thing owned by the account.|
|[ThingAllow](#thingallow)| 
|[ThingAllowService](#thingallowservice)| 
|[ThingDetails](#thingdetails)|This object hold details for a Thing.|
|[ThingStub](#thingstub)| |
|[TokenRequests](#tokenrequests)|This objects holds information about ``newNodeToRead`` and ``newNodeToControl`` account events raised after Thing receives "new" read and control requests from party with a specified token. This object is used in the [AccountEvents](#accountevents) object to group account events by ``serviceRequests``, ``deviceRequests`` and ``userRequests``.
|[UserInfoStub](#userinfostub)|This objects represents a single registration units registered for an account.|

### AccountEvent 

This object represents a single account event that is raised for any of the Things owned by the current Account.

|Field | Type | Description |
|:---|:---|:---|
|objectId |number|The ID of the account event.|
|eventType |[AccountEventTypeValue](#accounteventtypevalue)| The account event type.|
|eventTypeString |[AccountEventType](#accounteventtype)|The account event type string.|
|thingId |number|The ID of the Thing connected to the event.|
|thing |[Thing](#thing)|Thing connected to the event.|
|accountId|number|The ID of the account.|
|referenceId |number|The ID of a reference object. The reference object is of type [NewNodeToRead](#newNodeToRead)|
|referenceId2 |number|The ID of a reference object. The reference object is of type [NewNodeToControl](#newNodeToControl)|
|reference |any|The reference object is of type [NewNodeToRead](#newNodeToRead)|
|reference2 |any|The reference object is of type [NewNodeToControl](#newNodeToControl)|

### AccountEvents

This object holds information about multiple account events that has occurred for Things owned by the current Account. Events caused by `friendRequests` and `claim` events are grouped together. Events caused by "new" read or control requests are grouped by the requesting party  ``jidRequests``, ``serviceRequests``, ``deviceRequests`` and ``userRequests``.

Field|Type|Description
:---|:---|:---
accountId|number|The ID of the account 
count|number| The number of account events
hasEvents|boolean | If the account has events
friendRequests|[AccountEvent](#accountevent)[]|Account events raised to notfy new friend requests
claimedThings|[AccountEvent](#accountevent)[]| Account events raised when Things are claimed
serviceRequests|[TokenRequests](#tokenrequests)| Account events grouped by external services
deviceRequests|[TokenRequests](#tokenrequests)| Account events grouped by external devices
userRequests|[TokenRequests](#tokenrequests)| Account events grouped by external users
jidRequests|[JidRequests](#jidrequests)| Account events grouped by external readers

### AccountStub

This object represents a user account.

Field|Type|Description
:---|:---|:---
id|string| The ID of the account
password|string| The password of the account
oldPassword|string| The old password of the account
firstName|string| The first name of the account
middleName|string| The middle name of the account
lastName|string| The last name of the account
address|string|The address of the account
zip|string| The zip of the account
city|string| The city of the account
country|string| The country of the account
company|string| The company of the account
department|string| The department of the account
emailAddress|string| The email adddress of the account
cellularPhone|string| The cellular phone of the account
description|string| The description of the account
predefinedOwnerId|string| The predefined owner ID of the account
language|string| The language code for the language that the account uses
newEvents|boolean| If the account has new events
loggedIn|boolean|If the account is currentky logged in

### AllowServiceUser 

|Field | Type | Description |
|:---|:---|:---|
|userId|string|
|allow?|boolean|

### ControlRules

This object represents a set of control rules, which are grouped by [Extrenal Readers](#external-readers) (here controllers), [External Devices](#external-devices), [External Services](#external-services),  External Users, Parameters and Certificate Exceptions.

Field|Type| Description
:---|:---|:---
byService|[ControlRuleStub[]](#controlrulestub)| Control sub rules grouped by a specified [External Service](#extenal-services)
byDevice|[ControlRuleStub[]](#controlrulestub) |Control sub rules grouped by a specified [External Device](#extenal-devices)
byController|[ControlRuleStub[]](#controlrulestub)|Control sub rules grouped by a specified [External Reader](#extenal-readers)
byUser|[ControlRuleStub[]](#controlrulestub)|Control sub rules grouped by a specified [External User](#extenal-services)
byParameter|[ControlRuleStub[]](#controlrulestub)|Control sub rules grouped by a specified control parameter.
certificateExceptions|[CertificateExceptionStub[]](#certificateexceptionstub)|Control sub rules grouped by a specified [External Reader](#extenal-readers)

### ControlRuleStub

This object represents a control rule tree node in the tree of control rules, and each tree node has specific [rule type](#controlruletype), a value and have a set of [sub rules](#controlrules). Depending of the type of rule (#controlruletype), the ``value`` field can be wither a token, a JID or a control parameter name. If the rule type is:

- ``Controller``, the ``value`` field contains the JID for the [External Reader](#external-readers)
-  ``Device``, the ``value`` field contains the JID for the [External Device](#external-devices)
-  ``Service``, the ``value`` field contains the JID for the [External Service](#external-services)
-  ``User``, the ``value`` field contains the JID for the [External User](#external-services)
- ``Parameter``, the ``value`` field contains a control parameter name.

Field|Type| Description
:---|:---|:---
value|string| The value for the rule
displayName|string | The display name for the rule.
isToken|boolean | Id the value represents a token or not
allow|boolean  | If the current rule should be allowed or not
subRules|[ControlRules](#controlrules)|The sub rules
ruleType|[ControlRuleType](#controlruletype)| The rule type

### Device 

|Field | Type | Description |
|:---|:---|:---|
|objectId|number|
|accountId|number|
|blocked|boolean|
|readThings|[ThingAllow](#thingallow)[]|
|controlThings|[ThingAllow](#thingallow)[]|
|token|[Token](#token)|

### IsFriend

|Field | Type | Description |
|:---|:---|:---|
|thingJid|string|
|applicantId|number|
|applicantThingJid|string|
|friendship|boolean|

### JidRequests

This objects holds information about ``newNodeToRead`` and ``newNodeToControl`` account events raised after Thing receives "new" read and control requests from party with a specified JID. This object is used in the [AccountEvents](#accountevents) object.

Field|Type| Description
:---|:---|:---
jid|string | The JID for the [External Reader](#external-readers) that was requesting to read or control data from any of the Things owned by the Account. 
readRequests|[AccountEvent](#accountevent)[]| The read requests events that was originated by the [Extrenal Reader](#external-readers) identified by the ``jid`` parameter.
controlRequests|[AccountEvent](#accountevent)[]| The read requests events that was originated by the [Extrenal Reader](#external-readers) identified by the ``jid`` parameter.

### Reader

|Field | Type | Description |
|:---|:---|:---|
|objectId|number|
|accountId|number|
|blocked|boolean|
|readThings|[ThingAllow](#thingallow)[]|
|controlThings|[ThingAllow](#thingallow)[]|
|jid|string|

### ReadRules
This object represents a set of control rules, which are grouped by [Extrenal Readers](#external-readers), [External Devices](#external-devices), [External Services](#external-services),  External Users, Field Names, Field Types and Certificate Exceptions.

Field|Type
:---|:---
byService|[ReadRuleStub[]](#readrulestub)|Read sub rules grouped by a specified [ExternalReaders](#extenal-readers)
byDevice|[ReadRuleStub[]](#readrulestub)|Read sub rules grouped by a specified [External Device](#extenal-devices)
byReader|[ReadRuleStub[]](#readrulestub)|Read sub rules grouped by a specified [External Service](#extenal-services)
byUser|[ReadRuleStub[]](#readrulestub)|Read sub rules grouped by a specified [External User](#extenal-services)
byType|[ReadRuleStub[]](#readrulestub)|Read sub rules grouped by a specified field name (#extenal-services)
byField|[ReadRuleStub[]](#readrulestub)|Read sub rules grouped by a specified field type(#extenal-services)
certificateExceptions|[CertificateExceptionStub[]](#certificateexceptionstub)|

### ReadRuleStub

This object represents a control rule tree node in the tree of control rules, and each tree node has specific [rule type](#controlruletype), a value and have a set of [sub rules](#controlrules). Depending of the type of rule (#controlruletype), the ``value`` field can be wither a token, a JID or a control parameter name. If the rule type is:

- ``Reader``, the ``value`` field contains the JID for the [External Reader](#external-reader)
- ``Device``, the ``value`` field contains the JID for the [External Device](#external-device)
- ``Service``, the ``value`` field contains the JID for the [External Service](#external-service)
- ``User``, the ``value`` field contains the JID for the [External User](#external-user)
- ``Field``, the ``value`` field contains a field name, e.g. ``"Temperature"``
- ``Type``, the ``value`` field contains a field type

Field|Type| Description
:---|:---|:---
value|string| The value for the rule
displayName|string | The display name for the rule.
isToken|boolean | Id the value represents a token or not
allow|boolean  | If the current rule should be allowed or not
subRules|[ReadRules](#readrules) | The sub rules
ruleType|[ReadRuleType](#readruletype) | The rule type

### Service

|Field | Type | Description |
|:---|:---|:---|
|objectId|number|
|accountId|number|
|blocked|boolean|
|readThings|[ThingAllowService](#thingallowservice)[]|
|controlThings|[ThingAllowService](#thingallowservice)[]|
|token|[Token](#token)|
|userTokens|[Token](#token)[]|

### TagStub

This object represent a single tag and is used when storing a set of tags for a Thing in the registry.  Each tag has a name and a value, and can be either of type string or a numerical tag, see also the [TagStubType](#tagstubtype) enumeration.

|Field|Type| Description|
|:---|:--- |:---|
|name|string | The name of the tag, e.g. ``"Class"``, ``"SerialNumber"``.|
|value|string | The value of the tag, e.g. ``"Temperature"``.|
|tagType|[TagStubType](#tagstubtype)| The type of the tag: ``Numerical`` or ``String``.|

### Thing

This object holds readout and control account events for a token.

|Field|Type|Description
|:---|:---|:--| 
|objectId|number|The ID of the Thing
|jid|string|The JID of the Thing or the JID of the concentrator (if the Thing resides behind a concentrator)
|displayName|string|The display name of the Thing
|nodeId|string|The Node Id for the Thing (if the Thing is behind a concentrator)
|sourceId|string|The Source Id of the Thing (if the Thing is behind a concentrator)
|cacheType|string|The CacheType of the Thing (if the Thing is behind a concentrator)
|ownerJid|string| The JID for the Owner
|name|string| The name of the Thing
|nrRegister|number| Number of times the Thing has been registered
|nrUpdate|number|Number of times the Thing has been updated
|public|boolean|If the Thing is public
|canRead|boolean|If the Thing supports readout
|canConfig|boolean| If the Thing supports control
|hasGeoPosition|boolean| If the Thing has a geo position
|friends|[IsFriend](#isfriend)[]| If the Thing
|tags|Tag[]| A list of tags for the Thing
|created|Date | The Date when the Thing was created
|latitude|number |The Latitude of the Thing
|longitude|number |The Longitude of the Thing
|label|string| The Label of the Thing
|isOnline|boolean| If the Thing is online
|behindConcentrator|boolean| If the Thing resides behind a Concentrator
|hasChildNodes|boolean (= false)| If the Thing has child nodes
|expanded|boolean| 

### ThingAllow 

|Field | Type | Description |
|:---|:---|:---|
|thing|[Thing](#thing)|
|allow?|boolean|

### ThingAllowService

|Field | Type | Description |
|:---|:---|:---|
|thing|Thing|
|allows|[AllowServiceUser](#allowserviceuser)[]|

### ThingDetail

This object holds readout and control rules for a Thing and property that tells if the Thing supports new friends.

Field|Type|Description
:---|:---|:--
thing|[Thing](#thing)| The Thing object
canRead|[CanRead](#canread)| The read rules for the Thing
canControl|[CanControl](#cancontrol)| The control rules for the Thing
allowNewFriends|boolean | If the Thing supports new friends

### ThingStub

Field|Type | Description
:---|:---|:---
Name|string| Name of the Thing
CanRead|boolean | If the Thing supports readout
CanConfig|boolean | If the Thing supports control
Public|boolean | If the Thing is publically available 
AllowNewFriends|boolean | If the Thing supports new friends.

### TokenRequests

This objects holds information about ``newNodeToRead`` and ``newNodeToControl`` account events raised after Thing receives "new" read and control requests from party with a specified token. This object is used in the [AccountEvents](#accountevents) object to group account events by ``serviceRequests``, ``deviceRequests`` and ``userRequests``.

Field|Type|Description| 
:---|:---|:---
token|[Token](#token)| The token
controlRequests|[AccountEvent](#accountevent)[]|Control request events from a exteral party identified by the token
readRequests|[AccountEvent](#accountevent)[]| Read request events from a exteral party identified by the token.

### UserInfoStub

This object holds information for a [registration device](#registration-devices). A registration device is like a Thing Owner XMPP representative (identified by its JID) and will allow the owner to access and control access rights for all Things that are claimed by this JID. 

Field|Type|Description
:---|:---|:--
jid|string|The JID of the registration device.
name|string|The Name of the registration device, given by the user, to be displayed in user interfaces.


## Enumerations

 >TODO AccountEventType enumeration in code

### AccountEventType

This enumeration is used in the [AccountEvent](#accountevent) data structure to describe the type of account event.

|Enum Value|Description
|:---|:---|
|friendshipRequest|Raised after "new" ``<isFriend>`` request
|thingClaimed|Raised after a new Thing has been claimed
|newNodeToRead|Raised after "new" ``<canRead>`` request
|certificateInvalidRead|Raised if an invalid certificate is used in a ``<canRead>`` request
|newNodeToControl|Raised after "new" ``<canRead>`` request
|certificateInvalidatedControl|Raised if an invalid certificate is used in a ``<canControl>`` request

### AccountEventTypeValue

This enumeration is used in the [AccountEvent](#accountevent) data structure to describe the type of account event.

|Enum Value|Description
|:---|:---|
|0| Raised after "new" ``<isFriend>`` request
|1| Raised after a new Thing has been claimed
|2| Raised  after "new" ``<canRead>`` request
|3| Raised if an invalid certificate is used in a ``<canRead>`` request 
|4| Raised  after "new" ``<canRead>`` request
|5| Raised if an invalid certificate is used in a ``<canControl>`` request

### ControlRuleType

This enumeration is used in the [ControlRuleStub](#controlrulestub) data structure to describe the type of information that is represented in the [ControlRuleStub](#controlrulestub) `Value` field.

|Enum Value|Description
|:---|:---|
|Service|This rule applies to a Service with ServiceToken given by the [ControlRuleStub](#controlrulestub) `Value` field.
|Device|This rule applies to a Device with DeviceToken given by the [ControlRuleStub](#controlrulestub) `Value` field.
|User|This rule applies to a User with UserToken given by the [ControlRuleStub](#controlrulestub) `Value` field.
|Controller|This rule applies to a controller with a JID given by the [ControlRuleStub](#controlrulestub) `Value` field.
|Parameter|This rule applies to a control parameter with Parameter Name given by the [ControlRuleStub](#controlrulestub) `Value` field. 

### TagStubType

This enumeration is used in the [TagStub](#tagstub) data structure to describe the type of tag that is represented in the [TagStub](#tagstub) `Value` field.

| Enum Value | Description |
|:---|:---|
| String | The Tag represents a string value |
| Numerical |The Tag represents a numerical value |

### ReadRuleType

This enumeration is used in the [ReadRuleStub](#readrulestub) data structure to describe the type of information that is represented in the [ReadRuleStub](#readrulestub) `Value` field.

|Enum Value|Description
|:---|:---|
|Service|This rule applies to a Service with ServiceToken given by the [ReadRuleStub](#readrulestub) `Value` field.
|Device|This rule applies to a Device with DeviceToken given by the [ReadRuleStub](#readrulestub) `Value` field.
|User|This rule applies to a User with UserToken given by the [ReadRuleStub](#readrulestub) `Value` field.
|Reader|This rule applies to a Reader with JID given by the [ReadRuleStub](#readrulestub) `Value` field.
|Type|This rule applies to fields that have a Field Type given by the [ReadRuleStub](#readrulestub) `Value` field.
|Field|This rule applies to fields that have a Field Name given by the [ReadRuleStub](#readrulestub) `Value` field.


[//]: # ( )

[XEP-0347 Internet of Things - Discovery]: <https://xmpp.org/extensions/xep-0347.html>

[XEP-0324 Internet of Things - Provisioning]: <https://xmpp.org/extensions/xep-0324.html>

[XEP-0326 Internet of Things - Concentrators]: <https://xmpp.org/extensions/xep-0326.html>
