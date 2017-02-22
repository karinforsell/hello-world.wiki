## Introduction
This document describes the use case model for the XMPP communication to and from the Provisioning Server in the Clayster system. The Provisioning Server stores a set of rules defining: 

- who can communicate with whom (**friendship**)

and also

- which kind of operation that can be performed on a specific device:
 - accept/reject specific **readout** request, 
 - accept/reject specific **control** request 

- by whom:
 - **JID** of the requesting XMPP client, and 
 - (Optional) **Tokens** (device, service and/or user tokens), which identifies the requesting party 

( and finally ?? 

- if a user should have access to a specific service or not , see Note below)

> **Note:** 
Regarding requesting user tokens, [XEP-0324 Internet of Things - Provisioning] states the following in section **3.6.2 User access to service**: *"The provisioning server receives these credentials, and decides if the user should have access to the service or not, based on rules configured in the provisioning service. If the user is granted access, a userToken is generated and returned to the service"*.

Tokens can be used if you want to assign a particular device, service or user specific access rules, regardless of the JID used to perform the action:

- A device can reqest a **device token** from the Provisioning Server by submitting its X.509 certificate. 
- A service can reqest a **service token** from the Provisioning Server by submitting its X.509 certificate. 
- A service can also reqest a **user token** from the Provisioning Server by submitting user credentials.

The tokens can then be used in future requests and can be propagated in the network if multiple parties are being part of the operation. 

> Related Specifications:  
> [XEP-0324 Internet of Things - Provisioning]

## Actors

- [Device](#device)
- [Service](#service)

## Use Case List

- [Device checks friendship](#device-checks-friendship)
- [Device checks readout access](#device-checks-readout-access)
- [Device checks control access](#device-checks-control-access)
- [Provisioning Server removes friendship](#provisioning-server-removes-friendship)
- [Provisioning Server recommends friendship](#provisioning-server-recommends-friendship)
- [Provisioning Server clears device cache](#provisioning-server-clears-device-cache)
- [Device requests device token](#device-requests-device-token)
- [Service requests service token](#service-requests-service-token)
- [Service requests user token](#service-requests-user-token)
- [Service sends user logged in message](#service-sends-user-logged-in-message)


## Device checks friendship

When a [Device](#device) receives a "new" presence subscribe from an XMPP Client, it should always check with the Provisioning Server, whether or not it should accept or reject the presence subscribe.

###Step 1
The [Device](#device) sends an XMPP ``iq`` stanza of type ``get``  with an ``<isFriend>`` message to the system to ask if a spefified XMPP Client (identified by the ``jid`` attribute in the ``<isFriend>`` message) is to be considered a friend or not.  

```
 <iq type='get'
       from='device@example.org/device'
       to='provisioning.example.org'
       id='9'>
      <isFriend xmlns='urn:xmpp:iot:provisioning' jid='client1@example.org'/>
   </iq>
```

###Step 2
The system parses the incomming iq stanza request 

###Step 3  
The system checks the Provisioning Rules to see whether the Device has a friend rule with the specified XMPP Client, and if so whether the XMPP Client is to be considered a friend or not, see the different conditions 3.A, 3.B and 3.C below.

####Condition 3.A
If a friend rule for the [Device](#device) exists and the XMPP client is a friend, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<isFriendResponse>`` message with attribute ``result='true'`` back to the device:

```
  <iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='9'>
      <isFriendResponse xmlns='urn:xmpp:iot:provisioning' jid='client1@example.org' result='true'/>
   </iq>
                                
```

####Condition 3.B
If a friend rule for the [Device](#device) exists , but the XMPP client is not a friend, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<isFriendResponse>`` message with attribute ``result='false'`` back to the device:

```
  <iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='9'>
      <isFriendResponse xmlns='urn:xmpp:iot:provisioning' jid='client1@example.org' result='false'/>
   </iq>                            
```

####Condition 3.C
If a friend rule for the [Device](#device) does not exists, the system must able to notify the device owner about a new decision to make concerning the new friendship request. How this interaction with the owner is handled is described in the documents Use Case Model : Device Owner Portal and Use Case Model : REST API. Since the friend rule does not exist, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<isFriendResponse>`` message with attribute ``result='false'`` back to the device:

```
  <iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='9'>
      <isFriendResponse xmlns='urn:xmpp:iot:provisioning' jid='client1@example.org' result='false'/>
   </iq>                            
```

[Back to Use Case List](#use-case-list)


## Device checks readout access

When a [Device](#device) receives a "new" readout request from a party (XMPP Client together with tokens), it should always check with the Provisiong Server, whether or not it should accept or reject the readout request.

###Step 1
The [Device](#device) sends an XMPP ``iq`` stanza of type ``get`` with an ``<canRead>`` message to the system to ask if the specified XMPP Client (identified by the ``jid`` attribute in the ``<canRead>`` message), together with the optionally specified tokens (given by the ``deviceToken``, ``serviceToken`` and ``userTokens`` attributes in the ``<canRead>`` message) should be able to read data from the device:

```
 <iq type='get'
       from='device@example.org/device'
       to='provisioning.example.org'
       id='14'>
      <canRead xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' serviceToken='SERVICETOKEN1' userToken='USERTOKEN1'>
      </canRead>
   </iq>
```

In the ``canRead`` message, the device can optionally specify restrictions on which nodes (e.g. "Device03" and "Device08"), field types (e.g. momentary values and peak values), and/or field names (e.g. "Energy" and "Temperature" ) that the requsting party wants to get readout access to, for example:

```
 <iq type='get'
       from='concentrator@example.org/plc'
       to='provisioning.example.org'
       id='14'>
      <canRead xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' momentary='true' serviceToken='SERVICETOKEN1' userToken='USERTOKEN1'>
         <node nodeId='Device02'/>
         <node nodeId='Device03'/>
      </canRead>
   </iq>
```

###Step 2
The system parses the incomming iq stanza request 

###Step 3  
The system checks the Provisioning Rules to see whether the Device has a readout access rule defined for the requesting party (XMPP Client together with the tokens), and if so which of the requested data the requsting party is allowed to read, see the different conditions 3.A, 3.B, 3.C and 3.D below.

####Condition 3.A
If a readout access rule for the [Device](#device) exists and the requesting party (XMPP client together with tokens) is allowed to read all the requested data, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<canReadResponse>`` message with attribute ``result='true'`` back to the device:

```
<iq type='result'
       from='provisioning.example.org'
       to='concentrator@example.org/plc'
       id='14'>
      <canReadResponse xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' result='true'>
      </canReadResponse>
   </iq>
                                
```
####Condition 3.B
If a readout access rule for the [Device](#device) exists and requesting party (XMPP client together with tokens) is only allowed to read some nodes, some field names or some readout types in the requested data, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<canReadResponse>`` message with attribute ``result='true'`` back to the device, and in the message specify the node and field restrictions, for example:

```
<iq type='result'
       from='provisioning.example.org'
       to='concentrator@example.org/plc'
       id='14'>
      <canReadResponse xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' momentary='true' result='true'>
         <node nodeId='Device02'/>
      </canReadResponse>
   </iq>
                                
```
####Condition 3.C
If a readout access rule for the [Device](#device) exists and the requesting party (XMPP client together with tokens) is not allowed to read any of the requested data from the device, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<isFriendResponse>`` message with attribute ``result='false'`` back to the device:

```
  <iq type='result'
       from='provisioning.example.org'
       to='concentrator@example.org/plc'
       id='14'>
      <canReadResponse xmlns='urn:xmpp:iot:provisioning' jid='client1@example.org' result='false'/>
   </iq>                            
```

####Condition 3.C
If a readout access rule for the [Device](#device) does not exists, the system must able to notify the owner of the device about a new decision to be made concerning the readout request. How this interaction with the owner is handled is described in the documents Use Case Model : Device Owner Portal and Use Case Model : Device Owner Portal. Since the readout access rule does not exist, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<canReadResponse>`` message with attribute ``result='false'`` back to the device:

```
  <iq type='result'
       from='provisioning.example.org'
       to='concentrator@example.org/plc'
       id='14'>
      <canReadResponse xmlns='urn:xmpp:iot:provisioning' jid='client1@example.org' result='false'/>
   </iq>                            
```

[Back to Use Case List](#use-case-list)

## Device checks control access

When a [Device](#device) receives a "new" control request from an XMPP Client, it should always check with the Provisiong Server, whether or not it should accept or reject the readout request.

###Step 1
The [Device](#device) sends an XMPP ``iq`` stanza of type ``get`` with an ``<canRead>`` message to the system to ask if a specified XMPP Client (identified by the jid attribute in the ``<canControl>`` message), together with the optionally specified tokens (given by the ``deviceToken``, ``serviceToken`` and ``userTokens`` attributes in the ``<canControl>`` message) should be able start a readout from the device:

```
  <iq type='get'
       from='concentrator@example.org/plc'
       to='provisioning.example.org'
       id='18'>
      <canControl xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' serviceToken='SERVICETOKEN1' userToken='USERTOKEN1'>
      </canControl>
   </iq>
```

In the ``canControl`` message, the device can optionally specify restriction on which nodes (e.g. "Device03" and "Device08") and control parameters (e.g. "Fan1" ) to the XMPP Client wants to get control access to, e.g. 

```
  <iq type='get'
       from='concentrator@example.org/plc'
       to='provisioning.example.org'
       id='18'>
      <canControl xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' serviceToken='SERVICETOKEN1' userToken='USERTOKEN1'>
          <parameter name='Output'/>
      </canControl>
   </iq>
```

###Step 2
The system parses the incomming iq stanza request 

###Step 3  
The system checks the Provisioning Rules to see whether the Device has a control access rule defined for the requesting party (XMPP Client togteher with tokens), and if so which of the nodes and parameters that the requesting party is allowed to control, see the different conditions 3.A, 3.B, 3.C and 3.D below.

####Condition 3.A
If a control access rule for the [Device](#device) exists and the requsting party (XMPP client together with tokens) is allowed to control everything specified in the ``canControl`` request, the system sends an XMPP ``iq`` stanza of type ``result``  with an ``<canReadResponse>`` message with attribute ``result='true'`` back to the device:

```
 <iq type='result'
       from='provisioning.example.org'
       to='concentrator@example.org/plc'
       id='18'>
      <canControlResponse xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' result='true'/>
   </iq>
                                
```
####Condition 3.B
If a control access rule for the [Device](#device) exists and the requesting party (XMPP client together with tokens) is only allowed to control some nodes and/or some parameters in the request, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<canReadResponse>`` message with attribute ``result='true'`` back to the device, and in the message specifies the node and/or field restrictions, for example:

```
 <iq type='result'
       from='provisioning.example.org'
       to='concentrator@example.org/plc'
       id='18'>
      <canControlResponse xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' result='true'>
          <node nodeId='DigitalOutput2'/>
          <node nodeId='DigitalOutput3'/>
      </canControlResponse>
   </iq>                          
```
####Condition 3.C
If a readout access rule for the [Device](#device) exists and the requsting party (XMPP client together with tokens) is not allowed to control the device as requested, the system sends an XMPP ``iq`` stanza of type ``result`` with an ``<canControlResponse>`` message with attribute ``result='false'`` back to the device:

```
   <iq type='result'
       from='provisioning.example.org'
       to='concentrator@example.org/plc'
       id='18'>
      <canControlResponse xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' result='false'/>
   </iq>                        
```

####Condition 3.D
If a control access rule for the [Device](#device) does not exists, the system must able to notify the owner of the device about a new descission to be made concerning the control request. How this interaction with the owner is handled is described in the documents Use Case Model : REST API. Since the readout access rule does not exist, the system sends an XMPP ``iq`` stanza of type ``result``  with an ``<canControlResponse>`` message with attribute ``result='false'`` back to the device:

```
   <iq type='result'
       from='provisioning.example.org'
       to='concentrator@example.org/plc'
       id='18'>
      <canControlResponse xmlns='urn:xmpp:iot:provisioning' jid='master@example.org' result='false'/>
   </iq>                           
```

[Back to Use Case List](#use-case-list)


## Provisioning Server removes friendship

If the Provisioning Server decides that two friends in the network should no longer be friends and communicate with each other, it simply sends a XMPP ``message`` to at least one of the friends as follows:

```
 <message from='provisioning.example.org'
            to='device@example.org'>
      <unfriend xmlns='urn:xmpp:iot:provisioning' jid='client2@example.org'/>
   </message>
```

The provisioning server should only send such messages to clients that have previously asked the provisioning server if friendship requests should be accepted or not.

[Back to Use Case List](#use-case-list)


## Provisioning Server recommends friendship

The Provisioning Server can, apart from accepting new friendships and rejecting old friendships, also recommend new friendships. The Provisioning Server simply sends an XMPP ``message`` stanza with a ``friend`` message to one or both of the soon to be friends, as follows:
   
```                 
   <message from='provisioning.example.org'
            to='device@example.org'>
      <friend xmlns='urn:xmpp:iot:provisioning' jid='client2@example.org'/>
   </message>
```
                
Note that the receptor can still ask the Provisioning Server if it can form a friendship with the suggested friend, using the ``isFriend`` command.

[Back to Use Case List](#use-case-list)


## Provisioning Server clears device cache

When the provisioning server updates access rights and user privileges in the system, it will send a clearCache command to corresponding devices. If a device was offline during the change, the provisioning server must send the clearCache message when the device comes online again. To acknowledge the receipt of the command, the client responds with a clearCacheResponse element. This response message does not contain any information on what was done by the client. It simply acknowledges the receipt of the command, to make sure the provisioning server does not resend the clear cache command again.

>**Note:** 
The clearCache command does not include information on what has been changed, so the device needs to clear the entire cache. This to avoid complexities in making sure updates made to the provisioning rules works in all cases, and to minimize complexity in the implementation of the protocol on the sensor side. It is also not deemed to decrease network performance, since changing provisioning rules for a device is an exceptional event and therefore does not affect performance during normal operation.

### Step 1

The Provisioning Server sends a ``iq`` of type ``set`` to the device:

```
<iq type='set'
       from='provisioning.example.org'
       to='device@example.org'
       id='23'>
      <clearCache xmlns='urn:xmpp:iot:provisioning'/>
   </iq>
```

### Step 2

The device sends a ``clearCacheResponse`` back to the Provisioning Server informing the system on weather the cached was successfully cleared or not..


[Back to Use Case List](#use-case-list)


## Device requests device token

If you want to assign a particular device some specific privileges regardless of the JID it uses to perform the action, one can let the device request a token from the provisioning server. When requesting a token, the device  submitts the public part of the X.509 Certificate for the device.

###Step 1
The [device](#device) sends an XMPP ``iq`` stanza of type ``get`` with an ``<getToken>`` message to the system.  The message contains the public part of the X.509 Certificate for the device.

```
   <iq type='get'
       from='device@example.org/device'
       to='provisioning.example.org'
       id='4'>
      <getToken xmlns='urn:xmpp:iot:provisioning'>BASE-64 ENCODED PUBLIC X.509 CERTIFICATE</getToken>
   </iq>
```

###Step 2
The system parses the incomming iq stanza request 

###Step 3  
The system creates a challange for the X509 Certificate and stores the challange and the X509 Certificate togther with the request sequence number in a memory cache. 
>**Note: **
>The server must retain the challenge in the memory cache for at least one minute before assuming the challenge will go unresponded. 

###Step 4
The system first encrypts the Challange using the public key of the certificate and then base64 encoded the result.

###Step 5
The system sends an XMPP ``iq`` stanza of type ``result``  with an ``<getTokenChallenge>`` message back to the [device](#device):

```
<iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='4'>
      <getTokenChallenge xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED ENCRYPTED CHALLENGE</getTokenChallenge>
   </iq>
```

###Step 6
The  [device](#device) base64 decodes the incoming data in the ``<getTokenChallenge>`` and then decrypts the data using the private key of the certificate. Then, the  [device](#device) sends a new XMPP ``iq`` stanza of type ``get`` with a ``<getTokenChallengeResponse>`` message containg the result :

```
  <iq type='get'
       from='device@example.org/device'
       to='provisioning.example.org'
       id='5'>
      <getTokenChallengeResponse xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED RESULT</getTokenChallengeResponse>
   </iq>
```

###Step 7
The system parses the incomming iq stanza request 

###Step 8
The system checks if the incoming data in the message corresponds to the stored challenge for the certificate, see the different conditions 9.A, 9.B and 9.C below. 

####Condition 8.A
If the incoming data is correct, the system computes a token for the X509 Certificate and then stores a Token Data object (containg the Token and the X509 Certificate)  in the system. The system then sends a XMPP ``iq`` stanza of type ``result``  with an ``<getTokenResponse>`` message to the [device](#device), which contains the Device Token string:

```
 <iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='5'>
      <getTokenResponse xmlns='urn:xmpp:iot:provisioning' token='TOKEN'/>
   </iq>
```

####Condition 8.B
If the incoming data is wrong, the system then sends a new XMPP ``iq`` stanza of type ``error``  with an ``<bad-request>`` message to the  [device](#device):

```
 <iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='5'>
      <error type='modify'>
         <bad-request xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

####Condition 8.C
If the sequence number identifying the challenge is not found on the system, the system returns a XMPP ``iq`` stanza of type ``error``  with an ``<item-not-found>`` message to the [device](#device):

```
  <iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='5'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

## Service requests service token

If you want to assign a particular service some specific privileges regardless of the JID it uses to perform the action, one can let the service request a token from the provisioning server. When requesting a token, the service submitts the public part of the X.509 Certificate for the service.

###Step 1
The [service](#service) sends an XMPP ``iq`` stanza of type ``get`` with an ``<getToken>`` message to the system.  The message contains the public part of the X.509 Certificate for the service.

```
   <iq type='get'
       from='service@example.org/service'
       to='provisioning.example.org'
       id='4'>
      <getToken xmlns='urn:xmpp:iot:provisioning'>BASE-64 ENCODED PUBLIC X.509 CERTIFICATE</getToken>
   </iq>
```

###Step 2
The system parses the incomming iq stanza request 

###Step 3  
The system creates a challange for the X509 Certificate and stores the challange and the X509 Certificate togther with the request sequence number in a memory cache. 
>**Note: **
>The server must retain the challenge in the memory cache for at least one minute before assuming the challenge will go unresponded. 

###Step 4
The system first encrypts the Challange using the public key of the certificate and then base64 encoded the result.

###Step 5
The system sends an XMPP ``iq`` stanza of type ``result`` with a ``<getTokenChallenge>`` message back to the [service](#service):

```
<iq type='result'
       from='provisioning.example.org'
       to='service@example.org/service'
       id='4'>
      <getTokenChallenge xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED ENCRYPTED CHALLENGE</getTokenChallenge>
   </iq>
```

###Step 6
The [service](#service) base64 decodes the incoming data in the ``<getTokenChallenge>`` and then decrypts the data using the private key of the certificate. Then, the [service](#service) sends a new XMPP ``iq`` stanza of type ``get``  with an ``<getTokenChallengeResponse>`` message containg the result :

```
  <iq type='get'
       from='service@example.org/service'
       to='provisioning.example.org'
       id='5'>
      <getTokenChallengeResponse xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED RESULT</getTokenChallengeResponse>
   </iq>
```

###Step 7
The system parses the incomming iq stanza request 

###Step 8
The system checks if the incoming data in the message, corresponds to the stored challenge for the certificate, see the different conditions 9.A, 9.B and 9.C below. 

####Condition 8.A
If the incoming data is correct, the system computes a token for the X509 Certificate and then stores a Token Data object (containg the Token and the X509 Certificate) in the system. The system then sends a XMPP ``iq`` stanza of type ``result``  with an ``<getTokenResponse>`` message to the [service](#service), which contains the Service Token string:

```
 <iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='5'>
      <getTokenResponse xmlns='urn:xmpp:iot:provisioning' token='TOKEN'/>
   </iq>
```

####Condition 8.B
If the incoming data is wrong, the system then sends a new XMPP ``iq`` stanza of type ``error`` with a ``<bad-request>`` message to the [service](#service):

```
 <iq type='result'
       from='provisioning.example.org'
       to='service@example.org/service'
       id='5'>
      <error type='modify'>
         <bad-request xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

####Condition 8.C
If the sequence number identifying the challenge is not found on the system, the system returns an XMPP ``iq`` stanza of type ``error``  with an ``<item-not-found>`` message to the [service](#service):

```
  <iq type='result'
       from='provisioning.example.org'
       to='service@example.org/service'
       id='5'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```
## Provisioning Server sends token challenge 

For reasons the Provisioning Server (system) determines, it can challenge the use of a token in any of the requests made to it. This is done by sending an XMPP ``iq`` stanza of type ``get``  with an ``<tokenChallenge>`` message to the party sending the token.

> **Note: ** 
> When a Provisioning Server wants to challange multiple tokens, separate tpken challanges are sent, one for each token being challanges.

###Step 1
The system sends an XMPP ``iq`` stanza of type ``get``  with an ``<tokenChallenge>`` message to the party sending the token, e.g.

```
<iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='4'>
      <getTokenChallenge xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED ENCRYPTED CHALLENGE</getTokenChallenge>
   </iq>
```

###Step 2
The receiving party (in the example above a device) base64 decodes the incoming data in the ``<tokenChallenge>`` and then decrypts the data using the private key of the certificate. Then, the party then sends a new XMPP ``iq`` stanza of type ``result``  with an ``<tokenChallengeResponse>`` message containg the result:

```
  <iq type='get'
       from='device@example.org/device'
       to='provisioning.example.org'
       id='5'>
      <tokenChallengeResponse xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED RESULT</tokenChallengeResponse>
   </iq>
```

[Back to Use Case List](#use-case-list)

## Service requests user token

###Step 1
The service sends an XMPP ``iq`` stanza of type ``get``  with an ``<canAccess>`` message to the system, 
containing the service token and the user credentails:

```
<iq type='get'
       from='service@example.org/service'
       to='provisioning.example.org'
       id='26'>
      <canAccess xmlns='urn:xmpp:iot:provisioning' serviceToken='SERVICETOKEN1'>
          <credentials type='IpAddress' value='10.0.0.1'/>
          <credentials type='Longitude' value='123.45'/>
          <credentials type='Latitude' value='67.89'/>
      </canAccess>
   </iq>
```

###Step 2
The system parses the incomming iq stanza request 

###Step 3 
The system checks if the service token in the request is valid *( and the Provisioning Server has User access rules defined for this service and user)*, and if so whether the user is allowed to use the service or not, see the different conditions 3.A, 3.B and 3.C below. 

####Condition 3.A
If the service token is valid *(and the Provisiong server has User access rules defined for this service and user, and the user is allowed to use the server)*, the system computes a token for the user, based in the service token and the list of credentials and then stores a Token Data object (containg the Token and the list of credentials) in the system. The system then sends a XMPP ``iq`` stanza of type ``result``  with an ``<getTokenResponse>`` message to the [service](#service), which contains the Service Token string:

```
  <iq type='result'
       from='provisioning.example.org'
       to='service@example.org/service'
       id='26'>
      <canAccessResponse xmlns='urn:xmpp:iot:provisioning' userToken='USERTOKEN1' result='true'/>
   </iq>
```

####Condition 3.B
If the service token is invalid *(or the Provisiong Server has user access rules defined for the service and user, but the user is not allowed to use the server), the system then sends a XMPP ``iq`` stanza of type ``result`` with an ``canAccessResponse>`` message to the [service](#service)  with attribute ``result='false'`` back to the device:

```
  <iq type='result'
       from='provisioning.example.org'
       to='service@example.org/service'
       id='26'>
      <canAccessResponse xmlns='urn:xmpp:iot:provisioning' result='false'/>
   </iq>
```

####Condition 3.C
If the incoming data is wrong, the system sends a new XMPP ``iq`` stanza of type ``error`` with a ``<bad-request>`` message to the [service](#service):

```
 <iq type='result'
       from='provisioning.example.org'
       to='service@example.org/service'
       id='5'>
      <error type='modify'>
         <bad-request xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

[Back to Use Case List](#use-case-list)


## Service sends user logged in message

###Step 1

The service sends a XMPP ``message`` stanza with an ``userLoggedIn`` message to notify the system that a user has logged in to the service.

```
<message from='service@example.org/service'
            to='provisioning.example.org'>
      <userLoggedIn xmlns='urn:xmpp:iot:provisioning' serviceToken='SERVICETOKEN1' userToken='USERTOKEN1' userName='Kermit' />
   </message>
```

###Step 2

The system parses the incoming ``message`` stanza.


###Step 3

The system checks if a corresponding token object can be found in the database, see Condition 3.A, 3.B and 3.C below:

#### Condition 3.A

The corresponding Token object can be found in the database. The system updates the username property for the Token object stored in the database with the value specified in the ``username``attribute in the ``userLoggedIn`` message.

[Back to Use Case List](#use-case-list)


## Actor Definitions

In the following section all the Actors within the XMPP Thing Registry [Use Case Model](#use-case-list) are listed. An Actor is anything that exchanges data with the system, such as a user, external hardware or another system. 

###Device 
In the context of this use case model, a device represents a Thing connected to the Internet, which can communicate with other parties over XMPP.

###Service
In the context of this use case model, a service represents some software in another system that service users can connect to and interact with (using XMPP, HTTP or some other means). The service can identify users based on some credentials. The service can communicate with the Provisioning Server and Things over XMPP.


[//]: # ( )

[XEP-0347 Internet of Things - Discovery]: <https://xmpp.org/extensions/xep-0347.html>

[XEP-0324 Internet of Things - Provisioning]: <https://xmpp.org/extensions/xep-0324.html>

[XEP-0326 Internet of Things - Concentrators]: <https://xmpp.org/extensions/xep-0326.html>