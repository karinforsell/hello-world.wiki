## Introduction
This document describes the use case model for the Clayster Exchange web portal. 

## Actors

- [Owner](#owner)

## Use Case View

![Alt text](https://g.gravizo.com/g?
@startuml;
left to right direction;
skinparam packageStyle rectangle;
actor Owner;
rectangle {;
Owner -> (Registers new account);
Owner -> (Logs in with portal user credentials);
Owner -> (Logs in using TeliaEID);
Owner -> (Logs out);
Owner -> (Edits account);
Owner -> (Resets password for account);
@enduml
)


![Alt text](https://g.gravizo.com/g?
@startuml;
left to right direction;
skinparam packageStyle rectangle;
actor Owner;
rectangle  {;
Owner -- (Lists registration units);
Owner -- (Adds registration unit);
Owner -- (Edits registration unit);
Owner -- (Removes registration unit);
@enduml
)


![Alt text](https://g.gravizo.com/g?
@startuml;
left to right direction;
skinparam packageStyle rectangle;
actor Owner;
rectangle Readers-JIDs {;
Owner -- (Owner lists readers);
Owner -- (Owner blocks reader);
Owner -- (Owner deletes reader);
Owner -- (Owner edits control rules for reader);
Owner -- (Owner edits read rules for reader);
@enduml
)

![Alt text](https://g.gravizo.com/g?
@startuml;
left to right direction;
skinparam packageStyle rectangle;
actor Owner;
rectangle Devices-X509Certificates {;
Owner -- (Owner lists device);
Owner -- (Owner blocks device);
Owner -- (Owner deletes device);
Owner -- (Owner edits control rules for device);
Owner -- (Owner edits read rules for device);
@enduml
)

![Alt text](https://g.gravizo.com/g?
@startuml;
left to right direction;
skinparam packageStyle rectangle;
actor Owner;
rectangle Services-X509Certificates {;
Owner -- (Owner lists service);
Owner -- (Owner blocks service);
Owner -- (Owner deletes service);
Owner -- (Owner edits control rules for service);
Owner -- (Owner edits read rules for service);
@enduml
)

## Use Case List

- [Owner registers new account](#owner-registers-new-account)
- [Owner resets password for account](#owner-resets-password-for-account)
- [Owner logs in with portal user credentials](#owner-logs-in-using-portal-user-credentials)
- [Owner logs in using TeliaEID](#owner-logs-in-using-teliaeid)
- [Owner logs out](#owner-logs-out)
- [Owner edits account](#owner-edits-account)
- [Owner claims Thing](#owner-claims-thing)
- [Owner lists Things](#owner-lists-things)
- [Owner edits properties for Thing](#owner-disowns-thing)
- [Owner edits friendship rules for Thing](#owner-edits-friendship-rules-for-thing)
- [Owner edits read rules for Thing](#owner-edits-read-rules-for-thing)
- [Owner edits control rules for Thing](#owner-edits-control-rules-for-thing)
- [Owner clears cache for Thing](#owner-clears-cache-for-thing)
- [Owner resets rules for Thing](#owner-resets-rules-for-thing)
- [Owner receives and handles rules notifications](#owner-receives-and-handles-rules-notifications)
- [Owner lists registration units](#owner-lists-registration-units)
- [Owner adds registration unit](#owner-adds-registration-unit)
- [Owner edits registration unit](#owner-edits-registration-unit)
- [Owner removes registration unit](#owner-removes-registration-unit)
- [Owner lists services](#owner-lists-services)
- [Owner blocks service](#owner-blocks-service)
- [Owner deletes service](#owner-delets-service)
- [Owner edits control rules for service](#owner-edits-control-rules-for-service)
- [Owner edits read rules for service](#owner-edits-read-rules-for-service)
- [Owner lists devices](#owner-lists-devices)
- [Owner blocks device](#owner-blocks-device)
- [Owner deletes device](#owner-deletes-device)
- [Owner edits control rules for device](#owner-edits-control-rules-for-device)
- [Owner edits read rules for device](#owner-edits-read-rules-for-device)
- [Owner lists readers](#owner-lists-readers)
- [Owner blocks reader](#owner-blocks-reader)
- [Owner deletes reader](#owner-deletes-reader)
- [Owner edits control rules for reader](#owner-edits-control-rules-for-reader)
- [Owner edits read rules for reader](#owner-edits-read-rules-for-reader)

## Owner registers new account

### Step 1

The Owner open the Registration page for Thing Owners.

### Step 2

The Owner registers a new account by entering

- First name
- Last name
- Email
- Password
- Password Confirmation
- ? Language (This input field is missing in the registration today)

### Step 3

The validates the parameters, see the different conditions 3.A, 3.B and 3.C below.

#### Condition 3.A

If Owner has entered valid fields for a new account, the system...

[Back to Use Case List](#use-case-list)


## Owner resets password for account

[Back to Use Case List](#use-case-list)


## Owner logs in with portal user credentials

### Step 1

The Owner open the Login page for Thing Owners.

### Step 2

The Owner registers a new account by entering

- Email
- Password

### Step 3

The validates the parameters, see the different conditions 3.A and 3.B below.

#### Condition 3.A

If the Owner has entered valid login credentials, the user is logged in to the system and the Start Page is shown for the user. 

#### Condition 3.B

If the Owner has entered invalid login credentials, the user should be informed that the credentials are invalid.

[Back to Use Case List](#use-case-list)


## Owner logs in using TeliaEID

### Step 1

The Owner open the Login page for Thing Owners.

### Step 2

The Owner logs by entering 

- Swedish personnummer

### Step 3

The validates the parameters, see the different conditions 3.A and 3.B below.

#### Condition 3.A

If the Owner has entered valid login credentials, the user is logged in to the system and the Start Page is shown for the user. 

#### Condition 3.B

If the Owner has entered invalid login credentials, the user should be informed that the credentials are invalid.

[Back to Use Case List](#use-case-list)

## Owner updates account

### Step 1

The Owner opens the Edit Account page for Thing Owners. The Account page displays textboxes for:

- First Name
- Last Name
- Email (Disabled)
- Language
- New Password
- ?? Current Password (Disabled)

### Step 2

The Owner changes the values that he/she wanted to change and then presses the **Save** Button.


### Step 3

The validates the parameters, see the different conditions 3.A, 3.B and 3.C below.

#### Condition 3.A

If the Owner has entered valid login credentials, the user is logged in to the system and the Start Page is shown for the user. 

#### Condition 3.B

If the Owner has entered invalid login credentials, the user should be informed that the credentials are invalid.


[Back to Use Case List](#use-case-list)


## Owner to be claims Thing

### Step 1

The Owner opens the **Claim Thing dialog** by pressing the **Claim Thing** button from the Start Page. In order for the user to claim a Thing, the user must the neccessary collection of Key-Value pairs of

- **Tag Name**, e.g. Key, Class, Serial number
- **Tag Value**

to claim o device.

### Step 2

The Owner creates a list of key value pair, by 

- Selecting a Tag Name in a combobox that lists possible Key Names. 
- Enter the Tag Value in the text input box
- Pressing the **+** button

for every Key that are neccessary to add to the list. If the user needs to reset the list at any point, and start over after entering wrong values, the user can click the **Reset** button.


### Step 3

When all required Tags have been added to the list, the user continues the claiming processs, by pressing the **Claim** button. 

### Step 4

The system checks if such a Thing exists in the registry and that the Thing is not already claimed, see the different conditions 3.A, 3.B and 3.C below.

#### Condition 3.A

The Thing exists in the registry with exact the same Tag pairs and is not already claimed. 

#### Condition 3.B


[Back to Use Case List](#use-case-list)


## Owner lists Things

### Step 1

The Owner opens the start page that displays a list of Things that belongs to the Owner. The list item for each Thing should display:

-Thing display Name
-**Info** Button that lets the



[Back to Use Case List](#use-case-list)


## Owner edits properties for Thing

[Back to Use Case List](#use-case-list)


## Owner edits friendship rules for Thing

[Back to Use Case List](#use-case-list)


## Owner edits read rules for Thing

[Back to Use Case List](#use-case-list)


## Owner edits control rules for Thing

[Back to Use Case List](#use-case-list)


## Owner clears cache for Thing

[Back to Use Case List](#use-case-list)


## Owner clears cache for multiple Things

[Back to Use Case List](#use-case-list)


## Owner resets rules for Thing

[Back to Use Case List](#use-case-list)



## Owner receives and handles rules notifications

[Back to Use Case List](#use-case-list)


## Owner lists registration units

[Back to Use Case List](#use-case-list)


## Owner adds registration unit

[Back to Use Case List](#use-case-list)


## Owner edits registration unit

[Back to Use Case List](#use-case-list)


## Owner removes registration unit

[Back to Use Case List](#use-case-list)


## Actor Definitions

In the following section all the Actors within the XMPP Thing Registry [Use Case Model](#use-case-list) are listed. An Actor is anything that exchanges data with the system, such as a user, external hardware or another system. 

### Owner
 
In the context of this use case model, a owner represents a user that can own one or more Things that can log in via the Clayster Exchange Portal to claim Things and to administer provisioning rules for its own claimed Things.


[//]: # ( )

[XEP-0347 Internet of Things - Discovery]: <https://xmpp.org/extensions/xep-0347.html>

[XEP-0324 Internet of Things - Provisioning]: <https://xmpp.org/extensions/xep-0324.html>

[XEP-0326 Internet of Things - Concentrators]: <https://xmpp.org/extensions/xep-0326.html>