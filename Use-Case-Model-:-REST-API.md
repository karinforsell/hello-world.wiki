[toc]

# Device Owner REST API

## Authentication

There are possible login methods in order to access the REST API:
- [Using Email and Password](#using-email-and-password)
- [Using TeliaEID](#using-teliaeid)

### Using Email and password

#### Request an access token

The client first requests a JSON Web Token at using Basic Authentication. When using Basic Authentication, the credentials are submitted as a base64 encoded version of a string created as ``<email>:<password>``.

|Request|Authorization Header|
|:---|:---|
|``GET <serverUrl>/exchangetoken`` | ``Basic <base64-encoded-email-password-string>``|

The server validates the credentials, and if the credentials are valid the server creates a JSON Web Token and returns the token in the response body.

|Response Body|
|:---|
|``<token>``|

The client then saved the token in local storage, to use is subsequent requests (as long as the token is not expired).

#### Make API calls using the access token

The client uses the token is subsequent requests by using Bearer Authentication scheme, e.g.

|Request|Authorization Header|
|:---|:---|
|``GET <serverUrl>/api/v1.0/exchange/accounts`` | ``Bearer <token>``|


### Login using TeliaEID

// TODO



## Summary of Resources


### Accounts

The Accounts resource provides an API to access Thing Owner accounts. 

Resource URI|Resource Name
:---|:---
[GET accounts](#get-current-account)|Get current account
[POST accounts](#add-new-account)|Add new account
[PUT accounts](#update-current-account)|Update current account.
[POST accounts/{UserId}/passwordresetmail](#send-password-reset-mail)|Send password reset mail

### Account Events

Account event objects are created in the server when a Thing is claimed, and when the server receives a "new" ``<isfriend>``, ``<canRead>`` or ``<canControl>`` request from the Thing, intitiated by a requesting party that can be identified by its :

- **JID** (in this case the requster is called a **Reader**), and (optionally) a 
- **Token** (if the requsting party is a **Service**, **Device** and/or **User**).

There are 6 different account event types that can be raised (see ``eventType`` field in the [AccountEvent](#accountevent) object):

|Event Type | Description|
|:---|:---|
|0 = ``"friendshipRequest"`` | Raised after "new" ``<isFriend>`` request
|1 = ``"thingClaimed"`` | Raised after a new Thing has been claimed
|2 = ``"newNodeToRead"`` | Raised  after "new" ``<canRead>`` request
|3 = ``"certificateInvalidRead"`` | Raised if an invalid certificate is used in a ``<canRead>`` request 
|4 = ``"newNodeToControl"`` | Raised  after "new" ``<canRead>`` request
|5 = ``"certificateInvalidatedControl"`` | Raised if an invalid certificate is used in a ``<canControl>`` request 

Resource URI|Resource Name
:---|:---
[GET accountevents](#get-all-account-events)|Gets all account events
[GET accountevents/old](#get-all-account-events-ungrouped)|Gets all account events ungrouped
[PUT accountevents/acknowledge](#put-acknowlede-account-events)|Acknowledge account events
[PUT accountevents/{EventId}/friendships/{Action}](#put-accounteventseventidfriendshipsaction)|Allow or deny friendships 
[PUT accountevents/{EventId}/invalidcertificates/{Accept}](#put-accounteventseventidinvalidcertificatesaccept)|Allow or deny invalid certificates
[PUT accountevents/devicerules/{TokenId}/{Action}](#perform-action-for-service-request)|Perform action for external device request
[PUT accountevents/readerrules/{Jid}/{Action}](#perform-action-for-reader-request)|Perform action for external reader request|
[PUT accountevents/servicerules/{TokenId}/{Action}](#perform-action-for-service-request)|Perform action for external service request|

### Ownership
Resource URI|Description
:---|:---
[POST claim/{AddUserInfo?}](#post-claimadduserinfo)|Claim ownership of a thing.
[POST mine](#post-mine)|Claim ownership of a thing.
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#delete-thingsjidnodeidsourceidcachetype)|Disown a thing.

### Registration Unit
A registration unit is like a Thing Owner XMPP representative (identified by its JID) and will allow the owner to access and control access rights for all Things that are claimed by this JID. There is a two-request process for a user to add a device as a registration unit: the user must first send a [register registration unit request](#post-registrationdevices) by specifing JID and Name for the registration unit. When the system recives this request, it sends an XMPP message containing a pin code to the registration unit. In the last step, the user sends a [validate registration unit request](#post-registrationdevicesjidpin) with the correct PIN code to the system If the pin code is valid, the registration unit is added to the account.


Resource URI|Description
:---|:---
[GET userinfos](#get-registration_units)|Get a list of registration devices for an account.
[POST userinfos](#register-new-registration-unit)|Register new registration device to an account.
[DELETE userinfos/{Jid}](#delete-registration-unit)|Delete a registration device.
[PUT userinfos/{Jid}](#update-registration-unit)|Update a registration device.
[POST userinfos/{Jid}/pin](#validate-registration-unit)|Validate the registered registration device with a PIN code. If the pin code is valid, the registration device is added to the account.


### External Devices

This group of endpoints can be used to manage access rules for external devices (identified by a public certificate) that have been trying to read or control any of your Things. This resources lets you apply the same specific device rule for multiple Things at once, e.g. always deny a specific device (identified with its certificate) to control any of you Things. 

Resource URI|Description
:---|:---
[GET devices](#get-all-devices)|Get all devices that belong to the account.
[DELETE devices/{DeviceId}](#delete-devicesdeviceid)|Delete a device that belong to the account.
[GET devices/{DeviceId}](#get-devicesdeviceid)|Get a device that belong to the account.
[PUT devices/{DeviceId}/blocked/{Blocked}](#put-devicesdeviceidblockedblocked)|Set if a device should be blocked or not.
[PUT devices/{DeviceId}/controlrules/{Action}](#put-devicesdeviceidcontrolrulesaction)|Set control rules for things in a device.
[PUT devices/{DeviceId}/readrules/{Action}](#put-devicesdeviceidreadrulesaction)|Set read rules for things in a device.

### External Readers

This group of endpoints can be used to manage access rules for external clients (identified by a JID) that have been trying to  read or control any of your Things. This resources lets you apply the same rules for a specific device for multiple Things at once, e.g. always deny a specific device (identified with its certificate) to read any of you Things. 

Resource URI|Description
:---|:---
[GET readers](#get-readers)|Get all readers that belong to the account.
[DELETE readers/{Jid}](#delete-readersjid)|Delete a reader that belong to the account.
[GET readers/{Jid}](#get-readersjid)|Get a reader that belong to the account.
[PUT readers/{Jid}/blocked/{Blocked}](#put-readersjidblockedblocked)|Set if a reader should be blocked or not.
[PUT readers/{Jid}/controlrules/{Action}](#put-controllersjidreadrulesaction)|Set control rules for things in a reader.
[PUT readers/{Jid}/readrules/{Action}](#put-readersjidreadrulesaction)|Set read rules for things in a reader.

### External Services

This group of endpoints can be used to manage access rules for external services (identified by a public certificate) that have been trying to read or control any of your Things. This resources lets you apply the same rules for a specific service for multiple Things at once, e.g. always deny a specific service (identified with its certificate) to read any of you Things. 

Resource URI|Description
:---|:---
[GET services](#get-external-services)|Get External Services. 
[DELETE services/{ServiceId}](#delete-servicesserviceid)|Delete a service that belong to the account.
[GET services/{ServiceId}](#get-servicesserviceid)|Get a service that belong to the account.
[PUT services/{ServiceId}/blocked/{Blocked}](#put-servicesserviceidblockedblocked)|Set if a service should be blocked or not.
[PUT services/{ServiceId}/controlrules/{Action}/{UserId?}](#put-servicesserviceidcontrolrulesactionuserid?)|Set control rules for things in a service.
[PUT services/{ServiceId}/readrules/{Action}/{UserId?}](#put-servicesserviceidreadrulesactionuserid?)|Set read rules for things in a service.

### Thing Details

These resources lets you get detailed information about a Thing.

Resource URI|Description
:---|:---
[GET thingdetails/{Id}](#get-get-thing-detail)|Get a thing that belongs to the account.
[GET thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}](#get-thingdetailsjidnodeidsourceidcachetype)|Get a thing that belongs to the account.

### Thing Readout

These resources lets you perform a momentary readout of any of your Things.

Resource URI|Description
:---|:---
[GET thingreadout/{Jid}/{NodeId}/{SourceId}/{CacheType}](#get-thingreadoutjidnodeidsourceidcachetype)|Read fields from a Thing.

### Things

These resource lets you manage all Things

Resource URI|Description
:---|:---
[GET things](#get-things)|Get all things that belong to the account.
[GET things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#get-thingsjidnodeidsourceidcachetype)|Get a thing that belongs to the account.
[PUT things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#put-thingsjidnodeidsourceidcachetype)|Update thing properties.
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache](#delete-thingsjidnodeidsourceidcachetypecache)|Clear the cache in a Thing.
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/rules](#delete-thingsjidnodeidsourceidcachetyperules)|Reset all freindships, readout rules and config rules for a thing.
[GET things/{Jid}/online](#get-thingsjidonline)|Gets if a thing is online or not.
[PUT things/{ThingId}/controlrules](#put-thingsthingidcontrolrules)|Set the thing read rules.
[PUT things/{ThingId}/readrules](#put-thingsthingidreadrules)|Set the thing read rules.

### Thing Debug commands

Resource URI|Description
:---|:---
[POST things/{Jid}](#post-thingsjid)|Register a thing (debug).
[DELETE things/{Jid}/debug](#delete-thingsjiddebug)|Remove a thing.
[POST things/{Jid}/unregister](#post-thingsjidunregister)|Unregister a thing (debug).

### Thing Friends

These resource lets you manage the friends for a Thing

Resource URI|Description
:---|:---
[GET things/{Jid}/friends](#get-thingsjidfriends)|Get all friends that belongs to the thing.
[POST things/{Jid}/friends](#post-thingsjidfriends)|Add a friend rule to a Thing.
[DELETE things/{Jid}/friends/{ApplicantJid}](#delete-thingsjidfriendsapplicantjid)|Delete a friend rule from a thing.
[GET things/{Jid}/friends/{ApplicantJid}](#get-thingsjidfriendsapplicantjid)|Get a friend that belongs to the thing.
[PUT things/{Jid}/friends/{ApplicantJid}](#put-thingsjidfriendsapplicantjid)|Set friend status.

### Token

Resource URI|Description
:---|:---
[POST token](#post-token)|Update a token for an account.


## Resources

### Get current account

```
GET accounts
```

#### Description
Get an [AccountStub](#accountstub) object containing information about the current account.

#### Request Parameters
No Path or Query Parameters.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|200| OK|Success|[AccountStub](#accountstub)|

***

### Add new account

```
POST accounts
```

#### Description
Add a new account by submitting an [AccountStub](#accountstub) query parameter with information about the account to add.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
NewAccount|[AccountStub](#accountstub)|Query|Yes|The Account properties.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No content|

***

### Update current account

```
PUT accounts
```

#### Description
Update the current account by submitting an [AccountStub](#accountstub) Query parameter with information about the properties to update. 

> **Note**
>  The email address is used as the user name and will not be updated.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
UpdatedAccount|[AccountStub](#AccountStub)|Query|Yes|New account properties.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No content|

***

### Send password reset mail

```
POST accounts/{UserId}/passwordresetmail
```

#### Description
Send a mail containing a link to reset the password for an account.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
UserId|string|Path|Yes|User ID of the account

***

### Gets all account events

```
GET /accountevents
```

#### Description

Gets an [AccountEvents](#accountevents) object for the account, containg information about all new account events.

#### Request Parameters
No Path or Query Parameters.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|:---|
|200|OK|Success|[AccountEvents](#accountevents)|

***

### Update rule for friendship

```
PUT accountevents/{EventId}/friendships/{Action}
```

#### Description

Allow or deny new connections.

#### Request Parameters
Name|Type|Schema|Required|Description
:---|:---|:---|:---
EventId|Path|number|Yes|The AccountEvent id.
Action|Path|string|Yes|Action to perform on the friendship request event. **Valid values**: ``"`` 

> TODO Action string to Enumeration?


#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No-Content|


***

### Update rule for invalid certificates

```
PUT accountevents/{EventId}/invalidcertificates/{Accept}
```

#### Description
Perform an action for a control request from a client.

#### Request Parameters
Name|Type|Schema|Required|Description
:---|:---|:---|:---|:---
EventId|Path|number|Yes|The AccountEvent id.
Accept|Path|boolean|Yes|If invalid certificates should be accepted or not.**Valid values**: ``"`` 

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No-Content|

***

### Acknowledge account events

```
PUT accountevents/acknowledge
```

#### Description
Acknowledge a number of account events without any action.

#### Request Parameters

Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
``EventIds``|number[]|Query|Yes|The DB Object ID:s for the [AccountEvent](AccountEvent) to acknowledge.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No Content|

***
### Update device rules

```
PUT accountevents/devicerules/{TokenId}/{Action}
```
#### Description

Perform an action for a device request.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---
Action|string|Query|Yes|The device rules action to take.
TokenId|number|Query|Yes|TokenId for certificate based actions.

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No Content|

***

### Get ungrouped account events

```
GET accountevents/old
```

> TODO Change name to ungrouped?
> 
#### Description
Gets and array of [AccountEvent](#accountevent) containing all account events for the account.

#### Request Parameters
No Path or Query Parameters.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|:---|
|200| OK|Success|[AccountEvent](#accountevent)[]|

***

### Update reader (JID) rules

```
PUT accountevents/readerrules/{Jid}/{Action}
```

#### Description
Perform an action for a reader request.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
Action|string|Path|Yes|The service rules action to take.
Jid|string|Path|Yes|Reader Jid.

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No Content|

***

### Update service rules

```
PUT accountevents/servicerules/{TokenId}/{Action}
```

#### Description
Perform an action for a service request.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---
Action|string|Path|Required|The service rules action to take.
TokenId|number|Path|Required|TokenId for certificate based actions.

> TODO Action string to Enumeration?

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No Content|

***

### Claim ownership of Thing

```
POST claim/{AddUserInfo?}
```

#### Description
Claim ownership of a thing.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
AddUserInfo|boolean|Path|No|If a UserInfo object should be added to the account or not.
Tags|[TagStub](#tagstub)[]|Query|Yes|The meta tags needed to claim the thing.

***

### Get external devices

```
GET devices
```

#### Description
Get all external devices that belong to the account.

#### Request Parameters
No parameters.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|200| Accepted|Success|[Device](#device)|


***

### Delete external device

```
DELETE devices/{DeviceId}
```

#### Description
Delete a device that belong to the account.

#### Request Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device jid.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|202| Accepted|Success|No content|

***

### Get external device 

```
GET devices/{DeviceId}
```

#### Request Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device Jid.

***

````
### `PUT devices/{DeviceId}/blocked/{Blocked}`
Set if a device should be blocked or not.

#### Request Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device id.
Blocked|boolean|Required|If the device should be blocked or not.

***

### `PUT devices/{DeviceId}/controlrules/{Action}`
Set control rules for things in a device.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
DeviceId|number|Path|Yes|The device id.
Action|string|Path|Yes|The control rules action to take.
ThingIds|number[]|No|Query|The device can control these things.

***

### Update read rules for external device

```
PUT devices/{DeviceId}/readrules/{Action}
```

#### Description
Set read rules for things in a device.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
DeviceId|number|Path|Yes|The Service id.
Action|string|Path|Yes|The read rules action to take.
ThingIds|number[]|Query|No|The device can read these things.

***

### `POST mine`
Claim ownership of a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
SerialNumber|string|Optional|The thing registred serial number.
Key|string|Optional|The thing registred key.
Manufacturer|string|Optional|The thing registred manufacturer.
Model|string|Optional|The thing registred model.
Version|number|Optional|The thing registred version.

***
#### Get all external readers
```
GET readers
```
#### Description
Get all external readers (identified by JID) that have read or control rules defined for any of your Things. 

#### Request Parameters
No Path or Query Parameters.

***

#### Get external reader

```
GET readers/{Jid}
```
#### Description
Get all external readers (identified by JID) that have read or control rules defined for any of your Things. 

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---
Jid|string|Path|Yes|The reader Jid.

***

#### Delete external reader

```
DELETE readers/{Jid}
```

#### Description
Delete an external reader that have read or control rules defined for any of your Things. This will also delete all rules that are defined for this externalreader.

####Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Yes|The JID (XMPP Address) of the external reader.

***
### Update block rule for external reader

```
PUT readers/{Jid}/blocked/{Blocked}
```

#### Description
Set if a reader should be blocked or not.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
Jid|string|Required|The reader jid.
Blocked|boolean|Required|If the reader should be blocked or not.

***

### `PUT readers/{Jid}/controlrules/{Action}`
Set control rules for things in a reader.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The reader jid.
Action|string|Required|The control rules action to take.
ThingIds|number[]|Optional|The reader can control these things.

***

### `PUT readers/{Jid}/readrules/{Action}`
Set read rules for things in a reader.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The Service id.
Action|string|Required|The read rules action to take.
ThingIds|number[]|Optional|The reader can read these things.

***

### Get all external services

```
GET services
```

#### Description
Get all external services that have read or control rules defined for any of your Things. 

#### Request Parameters
No Path or Query Parameters.

***

### Get external service

```
GET services/{ServiceId}
```

#### Description
Get an external service that has read or control rules defined for any of your Things. 

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The DB Object Id for the external service.

>The DB Object Id for the external service.

***

### Delete  external service

```
DELETE services/{ServiceId}
```

#### Description
Delete an external service that have read or control rules defined for any of your Things. This will also delete all rules that are defined for this external service.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
ServiceId|number|Path|Required|The DB Object Id for the external service.

> TODO check Service Id description

***

### `PUT services/{ServiceId}/blocked/{Blocked}`
Set if a service should be blocked or not.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The Service id.
Blocked|boolean|Required|If the service should be blocked or not.

***

### `PUT services/{ServiceId}/controlrules/{Action}/{UserId?}`
Set control rules for things in a service.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The Service id.
Action|string|Required|The control rules action to take.
UserId|string|Optional|Set rule on  a specific user.
ThingIds|number[]|Optional|The service can control these things.

***

### Update read rules for external service
```
PUT services/{ServiceId}/readrules/{Action}/{UserId?}
```

#### Description
Set read rules for things in a service.

#### Request Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Yes|The Service id.
Action|string|Yes|The read rules action to take.
UserId|string|No|Set rule on  a specific user.
ThingIds|number[]|No|The reader can read these things.

***

### `GET TaskResults/{Key}`

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Key|number|Required|

***

### `DELETE Tasks/{Key}`

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Key|number|Required|

***

### `GET Tasks/{Key}`

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Key|number|Required|

***

### `POST test/accountevents`

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `DELETE test/websocketmessage/{Message}`
Remove a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Message|string|Required|

***

### `GET thingdetails/{Id}`
Get a thing that belongs to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Id|number|Required|Thing object Id.

***

```
### `GET thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}`
```

#### Description
Get a thing that belongs to the account.

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---:---||:---|:---
Jid|string|Path|Yes|The thing Jid to get.
NodeId|string|Path|No|The Node ID of the Thing if the Thing is behind a concentrator.
SourceId|string|Path|No|The Source Id of the Thing if the Thing is behind a concentrator.
CacheType|string|Path|No|Thing CacheType.

***

### `GET thingreadout/{Jid}/{NodeId}/{SourceId}/{CacheType}`
Read fields from a Thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to read fields from.
NodeId|string|Optional|Thing Node Id.
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.
MomentaryValues|boolean|Optional|Momentary meter values.
PeakValues|boolean|Optional|Peak values.
StatusValues|boolean|Optional|Status information.
Computed|boolean|Optional|Computed values.
Identity|boolean|Optional|Identity parameters.
HistoricalValuesSecond|boolean|Optional|Historical values per second.
HistoricalValuesMinute|boolean|Optional|Historical values per minute.
HistoricalValuesHour|boolean|Optional|Historical values per hour.
HistoricalValuesDay|boolean|Optional|Historical values per day.
HistoricalValuesWeek|boolean|Optional|Historical values per week.
HistoricalValuesMonth|boolean|Optional|Historical values per month.
HistoricalValuesQuarter|boolean|Optional|Historical values per quarter.
HistoricalValuesYear|boolean|Optional|Historical values per year.
HistoricalValuesOther|boolean|Optional|Historical values per other time base.

***

### Get all Things

```
GET things
```

#### Description
Get all Things that belong to the account.

#### Request Parameters
No URL Parameters.

#### Responses

|Code|Status|Description|Body
|:---|:---|:---|
|200| Accepted|Success|[Thing](#thing)[]|

***

### DEBUG - Register a Thing

```
POST things/{Jid}
```

#### Description
Register a thing (debug).

#### Request Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---
Jid|string|Path|Yes|The thing Jid to register.
SerialNumber|string|Query|Yes|The thing registred serial number.
Key|string|Query|Yes|The thing registred key.
Manufacturer|string|Query|No|The thing registred manufacturer.
Model|string|Query|No|The thing registred model.
Version|number|Query|No|The thing registred version.

***

### `DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}`
Disown a thing.

#### URL Parameters
Name|Schema|Type|Required|Description
:---|:---|:---|:---|:---
Jid|string|Path|Required|The thing Jid to disown.
NodeId|string|Path|Optional|Thing Node Id.
SourceId|string|Path|Optional|Thing Source Id.
CacheType|string|Path|Optional|Thing CacheType.
Force|boolean|Query|Optional|Force disown even if the Thing is offline.

***

### Get Thing

```
GET things/{Jid}/{NodeId}/{SourceId}/{CacheType}
```

#### Description

Get a thing that belongs to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get.
NodeId|string|Optional|Thing Node Id..
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.

***

### Update Thing

```
PUT things/{Jid}/{NodeId}/{SourceId}/{CacheType}`
```

#### Description
Get a thing that belongs to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to update properties on.
ThingStub|ThingStub|Required|New proprties for the thing.
NodeId|string|Optional|Thing Node Id..
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.

***

### Clear Cache

```
DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache
```

Clear the cache in a Thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get friends from.
NodeId|string|Optional|Thing Node Id..
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.

***

### `DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/rules`
Reset all freindships, readout rules and config rules for a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get friends from.
NodeId|string|Optional|Thing Node Id..
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.

***

### `DELETE things/{Jid}/debug`
Remove a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to unregister.

***

### `GET things/{Jid}/friends`
Get all friends that belongs to the thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get friends from.

***

### `POST things/{Jid}/friends`
Add a friend rule to a Thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to add a friend to.
ApplicantJid|string|Required|The applicant Jid to add.

***

### `DELETE things/{Jid}/friends/{ApplicantJid}`
Delete a friend rule from a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to remove.
ApplicantJid|string|Required|The applicant Jid to remove.

***

### `GET things/{Jid}/friends/{ApplicantJid}`
Get a friend that belongs to the thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get a friend from.
ApplicantJid|string|Required|The applicant Jid to add.

***

### `PUT things/{Jid}/friends/{ApplicantJid}`
Set friend status.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to set status on.
ApplicantJid|string|Required|The applicant Jid to set status on.
Status|boolean|Required|If friend reguest should be allowed or denied.

***

### `GET things/{Jid}/online`
Gets if a thing is online or not.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to check online status on.

***

### `POST things/{Jid}/unregister`
Unregister a thing (debug).

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to unregister.

***

### `PUT things/{ThingId}/controlrules`
Set the thing read rules.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ThingId|number|Required|The thing id.
ControlRules|ControlRules|Required|Thing Source Id.

***

### `PUT things/{ThingId}/readrules`
Set the thing read rules.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ThingId|number|Required|The thing id.
ReadRules|ReadRules|Required|Thing Source Id.

***

### `POST things/tags/{Jid}/{NodeId}/{SourceId}/{CacheType}/{TagType}/{TagName}/{TagValue}`
Disown a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to disown.
TagType|string|Required|
TagName|string|Required|
TagValue|string|Required|
NodeId|string|Optional|Thing Node Id..
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.

***

### `POST token`
Update a token for an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `GET userinfos`
Get a list of UserInfo for an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `POST userinfos`
Add a registration device to an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
UserInfoStub|UserInfoStub|Required|User info to add.

***

### `DELETE userinfos/{Jid}`
Update a registration device.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The Jid of the registration device.

***

### `PUT userinfos/{Jid}`
Update a registration device.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The Jid of the registration device.
Name|string|Required|The new name of the device.

***

### `POST userinfos/{Jid}/pin`
Validate a registration device with a PIN code.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The Jid of the registration device.
Pin|number|Required|The PIN code to verify the device with.



## Object Definitions

| Name | Description |
|:---|:---|
|[AccontEvent](#accountevent)|This object represents a single account event that is raised for any of the Things owned by the current Account.|
|[AccontEvents](#accountevents)|This object holds information about multiple account events that has occurred for Things owned by the current Account. Events caused by `friendRequests` and `claim` events are each grouped in separate arrays. Events caused by "new" read or control requests are grouped by the requesting party ``jidRequests``, ``serviceRequests``, ``deviceRequests`` and ``userRequests``.
|[AccontStub](#accountstub)|This object represents a user account.|
|[CertificateExceptionStub](#certificateexceptionstub)|This object represents a certificate exception. |
|[ControlRules](#controlrules)|This object represents the tree of control rules.|
|[ControlRuleStub](#controlrulestub)|This object represents a single control rule.|
|[JidRequests](#jidrequests)|This objects holds information about ``newNodeToRead`` and ``newNodeToControl`` account events raised after Thing receives "new" read and control requests from party with a specified JID. This object is used in the [AccountEvents](#accountevents) object.
|[ReadRules](#readrules)|This object represents the tree of control rules.|
|[ReadRuleStub](#readrulestub)|This object represents a single read rule.|
|[TagStub](#tagstub)||
|[Thing](#thing)||
|[ThingDetails](#thingdetails)||
|[ThingStub](#thingstub)| |
|[TokenRequests](#tokenrequests)|This objects holds information about ``newNodeToRead`` and ``newNodeToControl`` account events raised after Thing receives "new" read and control requests from party with a specified token. This object is used in the [AccountEvents](#accountevents) object to group account events by ``serviceRequests``, ``deviceRequests`` and ``userRequests``.
|[UserInfoStub](#userinfostub)|This objects represents a single registration units registered for an account.|

### AccountEvent 

This object represents a single account event that is raised for any of the Things owned by the current Account.

|Field | Type | Description |
|:---|:---|:---|
|objectId |number|DB Object ID for the account event.|
|eventType |[AccountEventTypeValue](#accounteventtypevalue)| The account event type.|
|eventTypeString |[AccountEventType](#accounteventtype)|The account event type string.|
|thingId |number|DB Object ID for the Thing connected to the event.|
|thing |[Thing](#thing)|Thing connected to the event.|
|accountId|number|DB Object ID for the account.|
|referenceId |number|DB Object ID for a reference object. The reference object is of type [NewNodeToRead](#newNodeToRead)|
|referenceId2 |number|DB Object ID for a reference object. The reference object is of type [NewNodeToControl](#newNodeToControl)|
|reference |any|The reference object is of type [NewNodeToRead](#newNodeToRead)|
|reference2 |any|The reference object is of type [NewNodeToControl](#newNodeToControl)|


### AccountEvents

This object holds information about multiple account events that has occurred for Things owned by the current Account. Events caused by `friendRequests` and `claim` events are grouped together. Events caused by "new" read or control requests are grouped by the requesting party  ``jidRequests``, ``serviceRequests``, ``deviceRequests`` and ``userRequests``.

Field|Type
:---|:---
accountId|number
count|number
hasEvents|boolean
friendRequests|[AccountEvent](#accountevent)[]
claimedThings|[AccountEvent](#accountevent)[]
serviceRequests|[TokenRequests](#tokenrequests)
deviceRequests|[TokenRequests](#tokenrequests)
userRequests|[TokenRequests](#tokenrequests)
jidRequests|[JidRequests](#jidrequests)

### AccountStub

This object represents a user account.

Field|Type
:---|:---
id|string|
password|string|
oldPassword|string|
firstName|string|
middleName|string|
lastName|string|
address|string|
zip|string|
city|string|
country|string|
company|string|
department|string|
emailAddress|string|
cellularPhone|string|
description|string|
predefinedOwnerId|string|
language|string|
newEvents|boolean|
loggedIn|boolean|

### ControlRules

This object represents the tree of control rules.

Field|Type
:---|:---
byService|[ControlRuleStub[]](#controlrulestub)
byDevice|[ControlRuleStub[]](#controlrulestub)
byController|[ControlRuleStub[]](#controlrulestub)
byUser|[ControlRuleStub[]](#controlrulestub)
byParameter|[ControlRuleStub[]](#controlrulestub)
certificateExceptions|[CertificateExceptionStub[]](#certificateexceptionstub)

### ControlRuleStub

This object represents a single control rule.

Field|Type
:---|:---
value|string
displayName|string
isToken|boolean
allow|boolean
subRules|[ControlRules](#controlrules)
ruleType|[ControlRuleType](#controlruletype)

### JidRequests

This objects holds information about ``newNodeToRead`` and ``newNodeToControl`` account events raised after Thing receives "new" read and control requests from party with a specified JID. This object is used in the [AccountEvents](#accountevents) object.

Field|Type 
:---|:---
jid|string
readRequests|[AccountEvent](#accountevent)[]
controlRequests|[AccountEvent](#accountevent)[]

### ReadRules

This object represents the tree of read rules.

Field|Type
:---|:---
byService|[ReadRuleStub[]](#readrulestub)|
byDevice|[ReadRuleStub[]](#readrulestub)|
byReader|[ReadRuleStub[]](#readrulestub)|
byUser|[ReadRuleStub[]](#readrulestub)|
byType|[ReadRuleStub[]](#readrulestub)|
byField|[ReadRuleStub[]](#readrulestub)|
certificateExceptions|[CertificateExceptionStub[]](#certificateexceptionstub)|

### ReadRuleStub

This object represents a single read rule.

Field|Type
:---|:---
value|string
displayName|string
isToken|boolean
allow|boolean
subRules|[ReadRules](#readrules)
ruleType|[ReadRuleType](#readruletype)


### TagStub

This object represent a single tag and is used when storing a set of tags for a Thing in the registry.  Each tag has a name and a value, and can be either of type string or a numerical tag, see also the [TagStubType](#tagstubtype) enumeration.

Field|Type| Description
:---|:--- |: ---
name|string | The name of the tag, e.g. ``"Class"``, ``"SerialNumber"``.
value|string | The value of the tag, e.g. ``"Temperature"``.
tagType|[TagStubType](#tagstubtype)| The type of the tag: ``Numerical`` or ``String``.

### Thing

This object holds readout and control account events for a token.

|Field|Type|Description
|:---|:---|:--| 
|objectId|number|The DB Object ID for the Thing
|jid|string|The JID for the Thing or JID for the Concentrator if the Thing resides behind a Concentrator.
|displayName|string|The display name for the Thing
|nodeId|string|The Node Id for the Thing, if the Thing resides behind a Concentrator
|sourceId|string|The Source Id for the Thing, if the Thing resides behind a Concentrator
|cacheType|string|The CacheType for the Thing, if the Thing resides behind a Concentrator
|ownerJid|string| The JID for the Owner
|name|string| The name of the Thing
|nrRegister|number| Number of times the Thing has been registered
|nrUpdate|number|Number of times the Thing has been updated
|public|boolean|If the Thing is public
|canRead|boolean|If the Thing supports readout
|canConfig|boolean| If the Thing supports control
|hasGeoPosition|boolean| If the Thing has a geo position
|friends|IsFriend[]
|tags|Tag[]| A list of tags for the Thing
|created|Date | The Date when the Thing DB Object was created
|latitude|number |The Latitude of the Thing
|longitude|number |The Longitude of the Thing
|label|string| The Label of the Thing
|isOnline|boolean| If the Thing is online
|behindConcentrator|boolean| If the Thing resides behind a Concentrator
|hasChildNodes|boolean (= false)| If the Thing has child nodes
|expanded|boolean| 

### ThingDetail 

This object holds readout and control account events for a token.

Field|Type|Description
:---|:---|:--
thing|[Thing](#thing)| The Thing object
canRead|[CanRead](#canread)| The read rules for the Thing
canControl|[CanControl](#cancontrol)| The control rules for the Thing
allowNewFriends|boolean | If the Thing supports new friends

### ThingStub

This object holds readout and control account events for a token.

Field|Type | Description
:---|:---|:---
Name|string| Name of the Thing
CanRead|boolean | If the Thing supports readout
CanConfig|boolean | If the Thing supports control
Public|boolean | If the Thing is publically available 
AllowNewFriends|boolean | If the Thing supports new friends.

### TokenRequests

This objects holds information about ``newNodeToRead`` and ``newNodeToControl`` account events raised after Thing receives "new" read and control requests from party with a specified token. This object is used in the [AccountEvents](#accountevents) object to group account events by ``serviceRequests``, ``deviceRequests`` and ``userRequests``.

Field|Type 
:---|:---
token|[Token](#token)
readRequests|[AccountEvent](#accountevent)[]
controlRequests|[AccountEvent](#accountevent)[]

### UserInfoStub

This object holds information for a [registration unit](#registration-units). A registration unit is like a Thing Owner XMPP representative (identified by its JID) and will allow the owner to access and control access rights for all Things that are claimed by this JID. 

Field|Type|Description
:---|:---|:--
jid|string|The JID of the registration unit.
name|string|The Name of the registration unit, given by the user, to be displayed in user interfaces.


## Enumerations

 >TODO AccountEventTupe enumeration in code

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

### TagStubType

This enumeration is used in the [TagStub](#tagstub) data structure to describe the type of tag that is represented in the [TagStub](#tagstub) `Value` field.

|Enum Value|Description|
|:---|:---|
|String|The Tag represents a string value.|
|Numerical|The Tag represents a numerical value.|

### ControlRuleType

This enumeration is used in the [ControlRuleStub](#controlrulestub) data structure to describe the type of information that is represented in the [ControlRuleStub](#controlrulestub) `Value` field.

|Enum Value|Description
|:---|:---|
|Service|This rule applies to a Service with ServiceToken given by the [ControlRuleStub](#controlrulestub) `Value` field.
|Device|This rule applies to a Device with DeviceToken given by the [ControlRuleStub](#controlrulestub) `Value` field.
|User|This rule applies to a User with UserToken given by the [ControlRuleStub](#controlrulestub) `Value` field.
|Controller|This rule applies to a controller with a JID given by the [ControlRuleStub](#controlrulestub) `Value` field.
|Parameter|This rule applies to a control parameter with Parameter Name given by the [ControlRuleStub](#controlrulestub) `Value` field.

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

