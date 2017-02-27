
# /Services/Exchange.ext
## List of Resource URIs

Resource URI|Description
:---|:---
[PUT services/{ServiceId}/blocked/{Blocked}](#PUT+services%2F%7BServiceId%7D%2Fblocked%2F%7BBlocked%7D)|services/{ServiceId}/blocked/{Blocked}
[PUT services/{ServiceId}/readrules/{Action}/{UserId?}](#PUT+services%2F%7BServiceId%7D%2Freadrules%2F%7BAction%7D%2F%7BUserId%3F%7D)|services/{ServiceId}/readrules/{Action}/{UserId?}
[PUT services/{ServiceId}/controlrules/{Action}/{UserId?}](#PUT+services%2F%7BServiceId%7D%2Fcontrolrules%2F%7BAction%7D%2F%7BUserId%3F%7D)|services/{ServiceId}/controlrules/{Action}/{UserId?}
[GET readers](#GET+readers)|readers
[GET readers/{Jid}](#GET+readers%2F%7BJid%7D)|readers/{Jid}
[DELETE readers/{Jid}](#DELETE+readers%2F%7BJid%7D)|readers/{Jid}
[PUT readers/{Jid}/blocked/{Blocked}](#PUT+readers%2F%7BJid%7D%2Fblocked%2F%7BBlocked%7D)|readers/{Jid}/blocked/{Blocked}
[PUT readers/{Jid}/readrules/{Action}](#PUT+readers%2F%7BJid%7D%2Freadrules%2F%7BAction%7D)|readers/{Jid}/readrules/{Action}
[PUT readers/{Jid}/controlrules/{Action}](#PUT+readers%2F%7BJid%7D%2Fcontrolrules%2F%7BAction%7D)|readers/{Jid}/controlrules/{Action}
[GET devices](#GET+devices)|devices
[GET devices/{DeviceId}](#GET+devices%2F%7BDeviceId%7D)|devices/{DeviceId}
[DELETE devices/{DeviceId}](#DELETE+devices%2F%7BDeviceId%7D)|devices/{DeviceId}
[PUT devices/{DeviceId}/blocked/{Blocked}](#PUT+devices%2F%7BDeviceId%7D%2Fblocked%2F%7BBlocked%7D)|devices/{DeviceId}/blocked/{Blocked}
[PUT devices/{DeviceId}/readrules/{Action}](#PUT+devices%2F%7BDeviceId%7D%2Freadrules%2F%7BAction%7D)|devices/{DeviceId}/readrules/{Action}
[PUT devices/{DeviceId}/controlrules/{Action}](#PUT+devices%2F%7BDeviceId%7D%2Fcontrolrules%2F%7BAction%7D)|devices/{DeviceId}/controlrules/{Action}
[POST token](#POST+token)|token
[GET things](#GET+things)|things
[GET things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#GET+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|things/{Jid}/{NodeId}/{SourceId}/{CacheType}
[GET thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}](#GET+thingdetails%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|thingdetails/{Jid}/{NodeId}/{SourceId}/{CacheType}
[GET thingdetails/{Id}](#GET+thingdetails%2F%7BId%7D)|thingdetails/{Id}
[PUT things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#PUT+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|things/{Jid}/{NodeId}/{SourceId}/{CacheType}
[GET things/{Jid}/friends](#GET+things%2F%7BJid%7D%2Ffriends)|things/{Jid}/friends
[GET things/{Jid}/friends/{ApplicantJid}](#GET+things%2F%7BJid%7D%2Ffriends%2F%7BApplicantJid%7D)|things/{Jid}/friends/{ApplicantJid}
[POST things/{Jid}/friends](#POST+things%2F%7BJid%7D%2Ffriends)|things/{Jid}/friends
[DELETE things/{Jid}/friends/{ApplicantJid}](#DELETE+things%2F%7BJid%7D%2Ffriends%2F%7BApplicantJid%7D)|things/{Jid}/friends/{ApplicantJid}
[PUT things/{Jid}/friends/{ApplicantJid}](#PUT+things%2F%7BJid%7D%2Ffriends%2F%7BApplicantJid%7D)|things/{Jid}/friends/{ApplicantJid}
[GET things/{Jid}/online](#GET+things%2F%7BJid%7D%2Fonline)|things/{Jid}/online
[POST claim/{AddUserInfo?}](#POST+claim%2F%7BAddUserInfo%3F%7D)|claim/{AddUserInfo?}
[POST mine](#POST+mine)|mine
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}](#DELETE+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|things/{Jid}/{NodeId}/{SourceId}/{CacheType}
[POST things/{Jid}](#POST+things%2F%7BJid%7D)|things/{Jid}
[POST things/{Jid}/unregister](#POST+things%2F%7BJid%7D%2Funregister)|things/{Jid}/unregister
[DELETE things/{Jid}/debug](#DELETE+things%2F%7BJid%7D%2Fdebug)|things/{Jid}/debug
[DELETE test/websocketmessage/{Message}](#DELETE+test%2Fwebsocketmessage%2F%7BMessage%7D)|test/websocketmessage/{Message}
[POST test/accountevents](#POST+test%2Faccountevents)|
[POST things/tags/{Jid}/{NodeId}/{SourceId}/{CacheType}/{TagType}/{TagName}/{TagValue}](#POST+things%2Ftags%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D%2F%7BTagType%7D%2F%7BTagName%7D%2F%7BTagValue%7D)|things/tags/{Jid}/{NodeId}/{SourceId}/{CacheType}/{TagType}/{TagName}/{TagValue}
[POST accounts](#POST+accounts)|accounts
[PUT accounts](#PUT+accounts)|accounts
[GET accounts](#GET+accounts)|accounts
[POST accounts/{UserId}/passwordresetmail](#POST+accounts%2F%7BUserId%7D%2Fpasswordresetmail)|accounts/{UserId}/passwordresetmail
[GET languages](#GET+languages)|languages
[POST userinfos](#POST+userinfos)|userinfos
[PUT userinfos/{Jid}](#PUT+userinfos%2F%7BJid%7D)|userinfos/{Jid}
[DELETE userinfos/{Jid}](#DELETE+userinfos%2F%7BJid%7D)|userinfos/{Jid}
[POST userinfos/{Jid}/pin](#POST+userinfos%2F%7BJid%7D%2Fpin)|userinfos/{Jid}/pin
[GET userinfos](#GET+userinfos)|userinfos
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/rules](#DELETE+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D%2Frules)|things/{Jid}/{NodeId}/{SourceId}/{CacheType}/rules
[PUT things/{ThingId}/readrules](#PUT+things%2F%7BThingId%7D%2Freadrules)|things/{ThingId}/readrules
[PUT things/{ThingId}/controlrules](#PUT+things%2F%7BThingId%7D%2Fcontrolrules)|things/{ThingId}/controlrules
[DELETE things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache](#DELETE+things%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D%2Fcache)|things/{Jid}/{NodeId}/{SourceId}/{CacheType}/cache
[GET thingreadout/{Jid}/{NodeId}/{SourceId}/{CacheType}](#GET+thingreadout%2F%7BJid%7D%2F%7BNodeId%7D%2F%7BSourceId%7D%2F%7BCacheType%7D)|thingreadout/{Jid}/{NodeId}/{SourceId}/{CacheType}
[GET accountevents/{EventId}/newnodetoread](#GET+accountevents%2F%7BEventId%7D%2Fnewnodetoread)|accountevents/{EventId}/newnodetoread
[GET accountevents/old](#GET+accountevents%2Fold)|accountevents/old
[GET accountevents](#GET+accountevents)|accountevents
[PUT accountevents/{EventId}/invalidcertificates/{Accept}](#PUT+accountevents%2F%7BEventId%7D%2Finvalidcertificates%2F%7BAccept%7D)|accountevents/{EventId}/invalidcertificates/{Accept}
[PUT accountevents/acknowledge](#PUT+accountevents%2Facknowledge)|accountevents/acknowledge
[PUT accountevents/{EventId}/friendships/{Action}](#PUT+accountevents%2F%7BEventId%7D%2Ffriendships%2F%7BAction%7D)|accountevents/{EventId}/friendships/{Action}
[PUT accountevents/servicerules/{TokenId}/{Action}](#PUT+accountevents%2Fservicerules%2F%7BTokenId%7D%2F%7BAction%7D)|accountevents/servicerules/{TokenId}/{Action}
[PUT accountevents/readerrules/{Jid}/{Action}](#PUT+accountevents%2Freaderrules%2F%7BJid%7D%2F%7BAction%7D)|accountevents/readerrules/{Jid}/{Action}
[PUT accountevents/devicerules/{TokenId}/{Action}](#PUT+accountevents%2Fdevicerules%2F%7BTokenId%7D%2F%7BAction%7D)|accountevents/devicerules/{TokenId}/{Action}
[GET services](#GET+services)|services
[GET services/{ServiceId}](#GET+services%2F%7BServiceId%7D)|services/{ServiceId}
[DELETE services/{ServiceId}](#DELETE+services%2F%7BServiceId%7D)|services/{ServiceId}
[GET Tasks/{Key}](#GET+Tasks%2F%7BKey%7D)|
[GET TaskResults/{Key}](#GET+TaskResults%2F%7BKey%7D)|
[DELETE Tasks/{Key}](#DELETE+Tasks%2F%7BKey%7D)|
Web Service Interface for the Provisioning server.
NOTE: These web services can ONLY be accessed through HTTPS.

***

### `PUT services/{ServiceId}/blocked/{Blocked}`
Set if a service should be blocked or not.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The Service id.
Blocked|boolean|Required|If the service should be blocked or not.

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

### `GET readers`
Get all readers that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `GET readers/{Jid}`
Get a reader that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The reader Jid.

***

### `DELETE readers/{Jid}`
Delete a reader that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The reader jid.

***

### `PUT readers/{Jid}/blocked/{Blocked}`
Set if a reader should be blocked or not.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The reader jid.
Blocked|boolean|Required|If the reader should be blocked or not.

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

### `PUT readers/{Jid}/controlrules/{Action}`
Set control rules for things in a reader.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The reader jid.
Action|string|Required|The control rules action to take.
ThingIds|number[]|Optional|The reader can control these things.

***

### `GET devices`
Get all devices that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `GET devices/{DeviceId}`
Get a device that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device Jid.

***

### `DELETE devices/{DeviceId}`
Delete a device that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device jid.

***

### `PUT devices/{DeviceId}/blocked/{Blocked}`
Set if a device should be blocked or not.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device id.
Blocked|boolean|Required|If the device should be blocked or not.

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

### `PUT devices/{DeviceId}/controlrules/{Action}`
Set control rules for things in a device.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
DeviceId|number|Required|The device id.
Action|string|Required|The control rules action to take.
ThingIds|number[]|Optional|The device can control these things.

***

### `POST token`
Update a token for an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `GET things`
Get all things that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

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

### `GET thingdetails/{Id}`
Get a thing that belongs to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Id|number|Required|Thing object Id.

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

### `GET things/{Jid}/friends`
Get all friends that belongs to the thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get friends from.

***

### `GET things/{Jid}/friends/{ApplicantJid}`
Get a friend that belongs to the thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to get a friend from.
ApplicantJid|string|Required|The applicant Jid to add.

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

### `POST claim/{AddUserInfo?}`
Claim ownership of a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
AddUserInfo|boolean|Optional|If a UserInfo object should be added to the account or not.
Tags|TagStub[]|Required|The meta tags needed to claim the thing.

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

### `POST things/{Jid}/unregister`
Unregister a thing (debug).

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to unregister.

***

### `DELETE things/{Jid}/debug`
Remove a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The thing Jid to unregister.

***

### `DELETE test/websocketmessage/{Message}`
Remove a thing.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Message|string|Required|

***

### `POST test/accountevents`

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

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

### `GET accounts`
Get an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `POST accounts/{UserId}/passwordresetmail`
Send a mail containing a link to reset the password for an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
UserId|string|Required|User ID of the account

***

### `GET languages`
Gets a list of available languages.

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

### `PUT userinfos/{Jid}`
Update a registration device.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The Jid of the registration device.
Name|string|Required|The new name of the device.

***

### `DELETE userinfos/{Jid}`
Update a registration device.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The Jid of the registration device.

***

### `POST userinfos/{Jid}/pin`
Validate a registration device with a PIN code.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Jid|string|Required|The Jid of the registration device.
Pin|number|Required|The PIN code to verify the device with.

***

### `GET userinfos`
Get a list of UserInfo for an account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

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

### `PUT things/{ThingId}/readrules`
Set the thing read rules.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ThingId|number|Required|The thing id.
ReadRules|ReadRules|Required|Thing Source Id.

***

### `PUT things/{ThingId}/controlrules`
Set the thing read rules.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ThingId|number|Required|The thing id.
ControlRules|ControlRules|Required|Thing Source Id.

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

### `GET accountevents/{EventId}/newnodetoread`
Get new node to read info

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
EventId|number|Required|The AccountEvent id.

***

### `GET accountevents/old`
Gets all account events.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `GET accountevents`
Gets all account events.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `PUT accountevents/{EventId}/invalidcertificates/{Accept}`
Perform an action for a control request from a client.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
EventId|number|Required|The AccountEvent id.
Accept|boolean|Required|If invalid certificates should be accepted or not

***

### `PUT accountevents/acknowledge`
Acknowledge an array of AccountEvent without any action.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
EventIds|number[]|Required|The AccountEvent ids.

***

### `PUT accountevents/{EventId}/friendships/{Action}`
Allow or deny new connections.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
EventId|number|Required|The AccountEvent id.
Action|string|Required|Action to perform on the friendship request event.

***

### `PUT accountevents/servicerules/{TokenId}/{Action}`
Perform an action for a service request.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Action|string|Required|The service rules action to take.
TokenId|number|Required|TokenId for certificate based actions.

***

### `PUT accountevents/readerrules/{Jid}/{Action}`
Perform an action for a reader request.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Action|string|Required|The service rules action to take.
Jid|string|Required|Reader Jid.

***

### `PUT accountevents/devicerules/{TokenId}/{Action}`
Perform an action for a device request.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Action|string|Required|The device rules action to take.
TokenId|number|Required|TokenId for certificate based actions.

***

### `GET services`
Get all services that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---

***

### `GET services/{ServiceId}`
Get a service that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The Service id.

***

### `DELETE services/{ServiceId}`
Delete a service that belong to the account.

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
ServiceId|number|Required|The Service id.

***

### `GET Tasks/{Key}`

#### URL Parameters
Name|Type|Required|Description
:---|:---|:---|:---
Key|number|Required|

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

###TagStub[]
Name|Type
:---|:---
Length|number|
LongLength|number|
Rank|number|
SyncRoot|Object|
IsReadOnly|boolean|
IsFixedSize|boolean|
IsSynchronized|boolean|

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

###CertificateExceptionStub[]
Name|Type
:---|:---
Length|number|
LongLength|number|
Rank|number|
SyncRoot|[Object](#Object)|
IsReadOnly|boolean|
IsFixedSize|boolean|
IsSynchronized|boolean|

###ControlRuleStub[]
Name|Type
:---|:---
Length|number|
LongLength|number|
Rank|number|
SyncRoot|[Object](#Object)|
IsReadOnly|boolean|
IsFixedSize|boolean|
IsSynchronized|boolean|

###ReadRuleStub[]
Name|Type
:---|:---
Length|number|
LongLength|number|
Rank|number|
SyncRoot|[Object](#Object)|
IsReadOnly|boolean|
IsFixedSize|boolean|
IsSynchronized|boolean|

###Nullable`1
Name|Type
:---|:---
HasValue|boolean|
Value|boolean|
