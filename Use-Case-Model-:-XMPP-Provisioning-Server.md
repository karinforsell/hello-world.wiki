## Introduction
This document describes the use case model for the XMPP communication to and from the Provisioning Server in the Clayster system. 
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

[Back to Use Case List](#use-case-list)


## Device checks readout access

[Back to Use Case List](#use-case-list)


## Device checks control access

[Back to Use Case List](#use-case-list)


## Provisioning Server removes friendship

[Back to Use Case List](#use-case-list)


## Provisioning Server recommends friendship

[Back to Use Case List](#use-case-list)


## Provisioning Server clears device cache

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

[Back to Use Case List](#use-case-list)


## Service sends user logged in message

[Back to Use Case List](#use-case-list)


## Actor Definitions

In the following section all the Actors within the XMPP Thing Registry [Use Case Model](#use-case-list) are listed. An Actor is anything that exchanges data with the system, such as a user, external hardware or another system. 

###Device 
In the context of this use case model, a device represents a Thing connected to the Internet, which can communicate with other parties over XMPP.

###Service
In the context of this use case model, a service represents some software in another system that service users can connect to and interact with. The service can communicate with the Provisioning Server and [Things](#thing) over XMPP.


[//]: # ( )

[XEP-0347 Internet of Things - Discovery]: <https://xmpp.org/extensions/xep-0347.html>

[XEP-0324 Internet of Things - Provisioning]: <https://xmpp.org/extensions/xep-0324.html>

[XEP-0326 Internet of Things - Concentrators]: <https://xmpp.org/extensions/xep-0326.html>