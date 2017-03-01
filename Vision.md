
# /Services/Exchange.ext
## List of Resource URIs

Resource URI|Description
:---|:---
[GET-accountevents](#get-accountevents)|Gets all account events.
[PUT-accountevents/{EventId}/friendships/{Action}](#put-accountevents%2F%7Beventid%7D%2Ffriendships%2F%7Baction%7D)|Allow or deny new connections.
[PUT-accountevents/{EventId}/invalidcertificates/{Accept}](#put-accountevents%2F%7Beventid%7D%2Finvalidcertificates%2F%7Baccept%7D)|Perform an action for a control request from a client.
[GET-accountevents/{EventId}/newnodetoread](#get-accountevents%2F%7Beventid%7D%2Fnewnodetoread)|Get new node to read info
[PUT-accountevents/acknowledge](#put-accountevents%2Facknowledge)|Acknowledge an array of AccountEvent without any action.
[PUT-accountevents/devicerules/{TokenId}/{Action}](#put-accountevents%2Fdevicerules%2F%7Btokenid%7D%2F%7Baction%7D)|Perform an action for a device request.
[GET-accountevents/old](#get-accountevents%2Fold)|Gets all account events.
[PUT-accountevents/readerrules/{Jid}/{Action}](#put-accountevents%2Freaderrules%2F%7Bjid%7D%2F%7Baction%7D)|Perform an action for a reader request.
[PUT-accountevents/servicerules/{TokenId}/{Action}](#put-accountevents%2Fservicerules%2F%7Btokenid%7D%2F%7Baction%7D)|Perform an action for a service request.
[GET-accounts](#get-accounts)|Get an account.
[POST-accounts](#post-accounts)|Add a new account.
[PUT-accounts](#put-accounts)|Update an existing account.
[POST-accounts/{UserId}/passwordresetmail](#post-accounts%2F%7Buserid%7D%2Fpasswordresetmail)|Send a mail containing a link to reset the password for an account.
[POST-claim/{AddUserInfo?}](#post-claim%2F%7Badduserinfo%3F%7D)|Claim ownership of a thing.
[GET-devices](#get-devices)|Get all devices that belong to the account.
[DELETE-devices/{DeviceId}](#delete-devices%2F%7Bdeviceid%7D)|Delete a device that belong to the account.
[GET-devices/{DeviceId}](#get-devices%2F%7Bdeviceid%7D)|Get a device that belong to the account.
[PUT-devices/{DeviceId}/blocked/{Blocked}](#put-devices%2F%7Bdeviceid%7D%2Fblocked%2F%7Bblocked%7D)|Set if a device should be blocked or not.
[PUT-devices/{DeviceId}/controlrules/{Action}](#put-devices%2F%7Bdeviceid%7D%2Fcontrolrules%2F%7Baction%7D)|Set control rules for things in a device.
[PUT-devices/{DeviceId}/readrules/{Action}](#put-devices%2F%7Bdeviceid%7D%2Freadrules%2F%7Baction%7D)|Set read rules for things in a device.
[GET-languages](#get-languages)|Gets a list of available languages.
[POST-mine](#post-mine)|Claim ownership of a thing.
[GET-readers](#get-readers)|Get all readers that belong to the account.
[DELETE-readers/{Jid}](#delete-readers%2F%7Bjid%7D)|Delete a reader that belong to the account.
[GET-readers/{Jid}](#get-readers%2F%7Bjid%7D)|Get a reader that belong to the account.
[PUT-readers/{Jid}/blocked/{Blocked}](#put-readers%2F%7Bjid%7D%2Fblocked%2F%7Bblocked%7D)|Set if a reader should be blocked or not.
[PUT-readers/{Jid}/controlrules/{Action}](#put-readers%2F%7Bjid%7D%2Fcontrolrules%2F%7Baction%7D)|Set control rules for things in a reader.
[PUT-readers/{Jid}/readrules/{Action}](#put-readers%2F%7Bjid%7D%2Freadrules%2F%7Baction%7D)|Set read rules for things in a reader.
[GET-services](#get-services)|Get all services that belong to the account.
[DELETE-services/{ServiceId}](#delete-services%2F%7Bserviceid%7D)|Delete a service that belong to the account.
[GET-services/{ServiceId}](#get-services%2F%7Bserviceid%7D)|Get a service that belong to the account.
[PUT-services/{ServiceId}/blocked/{Blocked}](#put-services%2F%7Bserviceid%7D%2Fblocked%2F%7Bblocked%7D)|Set if a service should be blocked or not.
[PUT-services/{ServiceId}/controlrules/{Action}/{UserId?}](#put-services%2F%7Bserviceid%7D%2Fcontrolrules%2F%7Baction%7D%2F%7Buserid%3F%7D)|Set control rules for things in a service.
[PUT-services/{ServiceId}/readrules/{Action}/{UserId?}](#put-services%2F%7Bserviceid%7D%2Freadrules%2F%7Baction%7D%2F%7Buserid%3F%7D)|Set read rules for things in a service.
[GET-TaskResults/{Key}](#get-taskresults%2F%7Bkey%7D)|
[DELETE-Tasks/{Key}](#delete-tasks%2F%7Bkey%7D)|
[GET-Tasks/{Key}](#get-tasks%2F%7Bkey%7D)|
[POST-test/accountevents](#post-test%2Faccountevents)|
[DELETE-test/websocketmessage/{Message}](#delete-test%2Fwebsocketmessage%2F%7Bmessage%7D)|Remove a thing.
[GET-thingdetails/{Id}](#get-thingdetails%2F%7Bid%7D)|Get a thing that belongs to the account.
[GET-thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}](#get-thingdetails%2F%7Bjid%7D%2F%7Bnodeid%7D%2F%7Bsourceid%7D%2F%7Bcachetype%7D)|Get a thing that belongs to the account.
[GET-thingreadout/{Jid}/{NodeId}/{SourceId}/{CacheType}](#get-thingreadout%2F%7Bjid%7D%2F%7Bnodeid%7D%2F%7Bsourceid%7D%2F%7Bcachetype%7D)|Read fields from a Thing.
[GET-things](#get-things)|Get all things that belong to the account.
[POST-things/{Jid}](#post-things%2F%7Bjid%7D)|Register a thing (debug).
[DELETE-things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#delete-things%2F%7Bjid%7D%2F%7Bnodeid%7D%2F%7Bsourceid%7D%2F%7Bcachetype%7D)|Disown a thing.
[GET-things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#get-things%2F%7Bjid%7D%2F%7Bnodeid%7D%2F%7Bsourceid%7D%2F%7Bcachetype%7D)|Get a thing that belongs to the account.
[PUT-things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#put-things%2F%7Bjid%7D%2F%7Bnodeid%7D%2F%7Bsourceid%7D%2F%7Bcachetype%7D)|Update thing properties.
[DELETE-things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache](#delete-things%2F%7Bjid%7D%2F%7Bnodeid%7D%2F%7Bsourceid%7D%2F%7Bcachetype%7D%2Fcache)|Clear the cache in a Thing.
[DELETE-things/{Jid}/{NodeId}/{SourceId}/{CacheType}/rules](#delete-things%2F%7Bjid%7D%2F%7Bnodeid%7D%2F%7Bsourceid%7D%2F%7Bcachetype%7D%2Frules)|Reset all freindships, readout rules and config rules for a thing.
[DELETE-things/{Jid}/debug](#delete-things%2F%7Bjid%7D%2Fdebug)|Remove a thing.
[GET-things/{Jid}/friends](#get-things%2F%7Bjid%7D%2Ffriends)|Get all friends that belongs to the thing.
[POST-things/{Jid}/friends](#post-things%2F%7Bjid%7D%2Ffriends)|Add a friend rule to a Thing.
[DELETE-things/{Jid}/friends/{ApplicantJid}](#delete-things%2F%7Bjid%7D%2Ffriends%2F%7Bapplicantjid%7D)|Delete a friend rule from a thing.
[GET-things/{Jid}/friends/{ApplicantJid}](#get-things%2F%7Bjid%7D%2Ffriends%2F%7Bapplicantjid%7D)|Get a friend that belongs to the thing.
[PUT-things/{Jid}/friends/{ApplicantJid}](#put-things%2F%7Bjid%7D%2Ffriends%2F%7Bapplicantjid%7D)|Set friend status.
[GET-things/{Jid}/online](#get-things%2F%7Bjid%7D%2Fonline)|Gets if a thing is online or not.
[POST-things/{Jid}/unregister](#post-things%2F%7Bjid%7D%2Funregister)|Unregister a thing (debug).
[PUT-things/{ThingId}/controlrules](#put-things%2F%7Bthingid%7D%2Fcontrolrules)|Set the thing read rules.
[PUT-things/{ThingId}/readrules](#put-things%2F%7Bthingid%7D%2Freadrules)|Set the thing read rules.
[POST-things/tags/{Jid}/{NodeId}/{SourceId}/{CacheType}/{TagType}/{TagName}/{TagValue}](#post-things%2Ftags%2F%7Bjid%7D%2F%7Bnodeid%7D%2F%7Bsourceid%7D%2F%7Bcachetype%7D%2F%7Btagtype%7D%2F%7Btagname%7D%2F%7Btagvalue%7D)|Disown a thing.
[POST-token](#post-token)|Update a token for an account.
[GET-userinfos](#get-userinfos)|Get a list of UserInfo for an account.
[POST-userinfos](#post-userinfos)|Add a registration device to an account.
[DELETE-userinfos/{Jid}](#delete-userinfos%2F%7Bjid%7D)|Update a registration device.
[PUT-userinfos/{Jid}](#put-userinfos%2F%7Bjid%7D)|Update a registration device.
[POST-userinfos/{Jid}/pin](#post-userinfos%2F%7Bjid%7D%2Fpin)|Validate a registration device with a PIN code.

# Clayster Exchange REST APIs

## Account Events

Resource URI|Description
:---|:---
[GET accountevents](#GET+accountevents)|Gets all account events.
[PUT accountevents/{EventId}/friendships/{Action}](#PUT+accountevents%2F%7BeventId%7D%2Ffriendships%2F%7Baction%7D)|Allow or deny new connections.
[PUT accountevents/{EventId}/invalidcertificates/{Accept}](#PUT+accountevents%2F%7BEventId%7D%2Finvalidcertificates%2F%7BAccept%7D)|Perform an action for a control request from a client.
[GET accountevents/{EventId}/newnodetoread](#GET+accountevents%2F%7BEventId%7D%2Fnewnodetoread)|Get new node to read info
[PUT accountevents/acknowledge](#PUT+accountevents%2Facknowledge)|Acknowledge an array of AccountEvent without any action.
[PUT accountevents/devicerules/{TokenId}/{Action}](#PUT+accountevents%2Fdevicerules%2F%7BTokenId%7D%2F%7BAction%7D)|Perform an action for a device request.
[GET accountevents/old](#GET+accountevents%2Fold)|Gets all account events.
[PUT accountevents/readerrules/{Jid}/{Action}](#PUT+accountevents%2Freaderrules%2F%7BJid%7D%2F%7BAction%7D)|Perform an action for a reader request.
[PUT accountevents/servicerules/{TokenId}/{Action}](#PUT+accountevents%2Fservicerules%2F%7BTokenId%7D%2F%7BAction%7D)|Perform an action for a service request.


## Accounts

Resource URI|Description
:---|:---
[GET accounts](#GET+accounts)|Get an account.
[POST accounts](#POST+accounts)|Add a new account.
[PUT accounts](#PUT+accounts)|Update an existing account.
[POST accounts/{UserId}/passwordresetmail](#POST+accounts%2F%7BUserId%7D%2Fpasswordresetmail)|Send a mail containing a link to reset the password for an account.

## Claim

Resource URI|Description
:---|:---
[POST claim/{AddUserInfo?}](#post-claim/{AddUserInfo?})|Claim ownership of a thing.


## Devices

Resource URI|Description
:---|:---
[GET devices](#get-devices)|Get all devices that belong to the account.
[DELETE devices/{DeviceId}](#delete-devices/{DeviceId})|Delete a device that belong to the account.
[GET devices/{DeviceId}](#get-devices/{DeviceId})|Get a device that belong to the account.
[PUT devices/{DeviceId}/blocked/{Blocked}](#put-devices/{DeviceId}/blocked/{Blocked})|Set if a device should be blocked or not.
[PUT devices/{DeviceId}/controlrules/{Action}](#put-devices/{DeviceId}/controlrules/{Action})|Set control rules for things in a device.
[PUT devices/{DeviceId}/readrules/{Action}](#put-devices/{DeviceId}/readrules/{Action})|Set read rules for things in a device.

## Languages

Resource URI|Description
:---|:---
[GET languages](#get-languages)|Gets a list of available languages.

## Mine

Resource URI|Description
:---|:---
[POST mine](#post-mine)|Claim ownership of a thing.

## Readers

Resource URI|Description
:---|:---
[GET readers](#get-readers)|Get all readers that belong to the account.
[DELETE readers/{Jid}](#delete-readers/{Jid})|Delete a reader that belong to the account.
[GET readers/{Jid}](#get-readers/{Jid})|Get a reader that belong to the account.
[PUT readers/{Jid}/blocked/{Blocked}](#put-readers/{Jid}/blocked/{Blocked})|Set if a reader should be blocked or not.
[PUT readers/{Jid}/controlrules/{Action}](#put-readers/{Jid}/controlrules/{Action})|Set control rules for things in a reader.
[PUT readers/{Jid}/readrules/{Action}](#put-readers/{Jid}/readrules/{Action})|Set read rules for things in a reader.

## Services

Resource URI|Description
:---|:---
[GET services](#get-services)|Get all services that belong to the account.
[DELETE services/{ServiceId}](#delete-services/{ServiceId})|Delete a service that belong to the account.
[GET services/{ServiceId}](#get-services/{ServiceId})|Get a service that belong to the account.
[PUT services/{ServiceId}/blocked/{Blocked}](#put-services/{ServiceId}/blocked/{Blocked})|Set if a service should be blocked or not.
[PUT services/{ServiceId}/controlrules/{Action}/{UserId?}](#put-services/{ServiceId}/controlrules/{Action}/{UserId?})|Set control rules for things in a service.
[PUT services/{ServiceId}/readrules/{Action}/{UserId?}](#put-services/{ServiceId}/readrules/{Action}/{UserId?})|Set read rules for things in a service.

## Things details

Resource URI|Description
:---|:---
[GET thingdetails/{Id}](#get-thingdetails/{Id})|Get a thing that belongs to the account.
[GET thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}](#get-thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType})|Get a thing that belongs to the account.

## Thing readout

Resource URI|Description
:---|:---
[GET thingreadout/{Jid}/{NodeId}/{SourceId}/{CacheType}](#GET+thingreadout%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|Read fields from a Thing.

## Things

Resource URI|Description
:---|:---
[GET things](#GET+things)|Get all things that belong to the account.
[POST things/{Jid}](#POST+things%2F%7BJid%7D)|Register a thing (debug).
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#DELETE+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|Disown a thing.
[GET things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#GET+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|Get a thing that belongs to the account.
[PUT things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#PUT+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|Update thing properties.
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache](#DELETE+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D%2Fcache)|Clear the cache in a Thing.
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/rules](#DELETE+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D%2Frules)|Reset all freindships, readout rules and config rules for a thing.
[DELETE things/{Jid}/debug](#DELETE+things%2F%7BJid%7D%2Fdebug)|Remove a thing.
[GET things/{Jid}/friends](#GET+things%2F%7BJid%7D%2Ffriends)|Get all friends that belongs to the thing.
[POST things/{Jid}/friends](#POST+things%2F%7BJid%7D%2Ffriends)|Add a friend rule to a Thing.
[DELETE things/{Jid}/friends/{ApplicantJid}](#DELETE+things%2F%7BJid%7D%2Ffriends%2F%7BApplicantJid%7D)|Delete a friend rule from a thing.
[GET things/{Jid}/friends/{ApplicantJid}](#GET+things%2F%7BJid%7D%2Ffriends%2F%7BApplicantJid%7D)|Get a friend that belongs to the thing.
[PUT things/{Jid}/friends/{ApplicantJid}](#PUT+things%2F%7BJid%7D%2Ffriends%2F%7BApplicantJid%7D)|Set friend status.
[GET things/{Jid}/online](#GET+things%2F%7BJid%7D%2Fonline)|Gets if a thing is online or not.
[POST things/{Jid}/unregister](#POST+things%2F%7BJid%7D%2Funregister)|Unregister a thing (debug).
[PUT things/{ThingId}/controlrules](#PUT+things%2F%7BThingId%7D%2Fcontrolrules)|Set the thing read rules.
[PUT things/{ThingId}/readrules](#PUT+things%2F%7BThingId%7D%2Freadrules)|Set the thing read rules.
[POST things/tags/{Jid}/{NodeId}/{SourceId}/{CacheType}/{TagType}/{TagName}/{TagValue}](#POST+things%2Ftags%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D%2F%7BTagType%7D%2F%7BTagName%7D%2F%7BTagValue%7D)|Disown a thing.

## User infos

Resource URI|Description
:---|:---
[GET userinfos](#GET+userinfos)|Get a list of UserInfo for an account.
[POST userinfos](#POST+userinfos)|Add a registration device to an account.
[DELETE userinfos/{Jid}](#DELETE+userinfos%2F%7BJid%7D)|Update a registration device.
[PUT userinfos/{Jid}](#PUT+userinfos%2F%7BJid%7D)|Update a registration device.
[POST userinfos/{Jid}/pin](#POST+userinfos%2F%7BJid%7D%2Fpin)|Validate a registration device with a PIN code.


***

### `GET accountevents`
Gets all account events.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `PUT accountevents/{EventId}/friendships/{Action}`
Allow or deny new connections.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
EventId|number|Required|The AccountEvent id.
Action|string|Required|Action to perform on the friendship request event.

***

### `PUT accountevents/{EventId}/invalidcertificates/{Accept}`
Perform an action for a control request from a client.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
EventId|number|Required|The AccountEvent id.
Accept|boolean|Required|If invalid certificates should be accepted or not

***

### `GET accountevents/{EventId}/newnodetoread`
Get new node to read info

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
EventId|number|Required|The AccountEvent id.

***

### `PUT accountevents/acknowledge`
Acknowledge an array of AccountEvent without any action.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
EventIds|number[]|Required|The AccountEvent ids.

***

### `PUT accountevents/devicerules/{TokenId}/{Action}`
Perform an action for a device request.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Action|string|Required|The device rules action to take.
TokenId|number|Required|TokenId for certificate based actions.

***

### `GET accountevents/old`
Gets all account events.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `PUT accountevents/readerrules/{Jid}/{Action}`
Perform an action for a reader request.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Action|string|Required|The service rules action to take.
Jid|string|Required|Reader Jid.

***

### `PUT accountevents/servicerules/{TokenId}/{Action}`
Perform an action for a service request.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Action|string|Required|The service rules action to take.
TokenId|number|Required|TokenId for certificate based actions.

***

### `GET accounts`
Get an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `POST accounts`
Add a new account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
NewAccount|AccountStub|Required|Account properties.

***

### `PUT accounts`
Update an existing account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
UpdatedAccount|[AccountStub](#AccountStub)|Required|New account properties.

***

### `POST accounts/{UserId}/passwordresetmail`
Send a mail containing a link to reset the password for an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
UserId|string|Required|User ID of the account

***

### `POST claim/{AddUserInfo?}`
Claim ownership of a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
AddUserInfo|boolean|Optional|If a UserInfo object should be added to the account or not.
Tags|TagStub[]|Required|The meta tags needed to claim the thing.

***

### `GET devices`
Get all devices that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `DELETE devices/{DeviceId}`
Delete a device that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device jid.

***

### `GET devices/{DeviceId}`
Get a device that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device Jid.

***

### `PUT devices/{DeviceId}/blocked/{Blocked}`
Set if a device should be blocked or not.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device id.
Blocked|boolean|Required|If the device should be blocked or not.

***

### `PUT devices/{DeviceId}/controlrules/{Action}`
Set control rules for things in a device.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device id.
Action|string|Required|The control rules action to take.
ThingIds|number[]|Optional|The device can control these things.

***

### `PUT devices/{DeviceId}/readrules/{Action}`
Set read rules for things in a device.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The Service id.
Action|string|Required|The read rules action to take.
ThingIds|number[]|Optional|The device can read these things.

***

### `GET languages`
Gets a list of available languages.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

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

### `GET readers`
Get all readers that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `DELETE readers/{Jid}`
Delete a reader that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The reader jid.

***

### `GET readers/{Jid}`
Get a reader that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The reader Jid.

***

### `PUT readers/{Jid}/blocked/{Blocked}`
Set if a reader should be blocked or not.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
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

### `GET services`
Get all services that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `DELETE services/{ServiceId}`
Delete a service that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The Service id.

***

### `GET services/{ServiceId}`
Get a service that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The Service id.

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

### `PUT services/{ServiceId}/readrules/{Action}/{UserId?}`
Set read rules for things in a service.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The Service id.
Action|string|Required|The read rules action to take.
UserId|string|Optional|Set rule on  a specific user.
ThingIds|number[]|Optional|The reader can read these things.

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

### `GET thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}`
Get a thing that belongs to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get.
NodeId|string|Optional|Thing Node Id..
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.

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

### `GET things`
Get all things that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `POST things/{Jid}`
Register a thing (debug).

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to register.
SerialNumber|string|Required|The thing registred serial number.
Key|string|Required|The thing registred key.
Manufacturer|string|Optional|The thing registred manufacturer.
Model|string|Optional|The thing registred model.
Version|number|Optional|The thing registred version.

***

### `DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}`
Disown a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to disown.
NodeId|string|Optional|Thing Node Id.
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.
Force|boolean|Optional|Force disown even if the Thing is offline.

***

### `GET things/{Jid}/{NodeId}/{SourceId}/{CacheType}`
Get a thing that belongs to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get.
NodeId|string|Optional|Thing Node Id..
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.

***

### `PUT things/{Jid}/{NodeId}/{SourceId}/{CacheType}`
Update thing properties.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to update properties on.
ThingStub|ThingStub|Required|New proprties for the thing.
NodeId|string|Optional|Thing Node Id..
SourceId|string|Optional|Thing Source Id.
CacheType|string|Optional|Thing CacheType.

***

### `DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache`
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


## Data Structures

###AccountStub
Name|Type
:---|:---
Id|string|
Password|string|
OldPassword|string|
FirstName|string|
MiddleName|string|
LastName|string|
Address|string|
Zip|string|
City|string|
Country|string|
Company|string|
Department|string|
EmailAddress|string|
CellularPhone|string|
Description|string|
PredefinedOwnerId|string|
Language|string|
NewEvents|boolean|
LoggedIn|boolean|

###TagStub
Name|Type
:---|:---
Name|string|
Value|string|
TagType|TagStubType|

###ThingStub
Name|Type
:---|:---
Name|string|
CanRead|Nullable`1|
CanConfig|[Nullable`1](#Nullable`1)|
Public|[Nullable`1](#Nullable`1)|
AllowNewFriends|[Nullable`1](#Nullable`1)|

###UserInfoStub
Name|Type
:---|:---
Jid|string|
Name|string|

###ControlRules
Name|Type
:---|:---
ByService|ControlRuleStub[]|
ByDevice|[ControlRuleStub[]](#ControlRuleStub[])|
ByController|[ControlRuleStub[]](#ControlRuleStub[])|
ByUser|[ControlRuleStub[]](#ControlRuleStub[])|
ByParameter|[ControlRuleStub[]](#ControlRuleStub[])|
CertificateExceptions|CertificateExceptionStub[]|

###ReadRules
Name|Type
:---|:---
ByService|ReadRuleStub[]|
ByDevice|[ReadRuleStub[]](#ReadRuleStub[])|
ByReader|[ReadRuleStub[]](#ReadRuleStub[])|
ByUser|[ReadRuleStub[]](#ReadRuleStub[])|
ByType|[ReadRuleStub[]](#ReadRuleStub[])|
ByField|[ReadRuleStub[]](#ReadRuleStub[])|
CertificateExceptions|[CertificateExceptionStub[]](#CertificateExceptionStub[])|

###CertificateExceptionStub
Name|Type
:---|:---
Thumbprint|string|
Allow|[Nullable`1](#Nullable`1)|

###ControlRuleStub
Name|Type
:---|:---
Value|string|
DisplayName|string|
IsToken|boolean|
Allow|[Nullable`1](#Nullable`1)|
SubRules|[ControlRules](#ControlRules)|
RuleType|ControlRuleType|

###ReadRuleStub
Name|Type
:---|:---
Value|string|
DisplayName|string|
IsToken|boolean|
Allow|[Nullable`1](#Nullable`1)|
SubRules|[ReadRules](#ReadRules)|
RuleType|ReadRuleType|

###Nullable`1
Name|Type
:---|:---
HasValue|boolean|
Value|boolean|

## Enumerations

###TagStubType
System.String[]

###ControlRuleType
enum ControlRuleType { Service, Device, User, Controller, Parameter }

###ReadRuleType
export enum ReadRuleType { Service, Device, User, Reader, Type, Field }
