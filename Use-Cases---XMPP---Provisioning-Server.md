Use Case Model
====

![Actors](https://upload.wikimedia.org/wikipedia/commons/5/5b/Robustness_Diagram_Actor.svg)![UseCases](https://upload.wikimedia.org/wikipedia/commons/1/13/Misuse_case_-_Use_Case.png)

----------

[TOC]


## Actors

In the following section all the Actors within the Clayster Exchange system ([Use Case Model](#use-cases)) are listed. An Actor is anything that exchanges data with the system, such as a user, external hardware or another system. 

####Concentrator 
Device managing a set of devices which it publishes on the XMPP network.  The specification [XEP-0326 Internet of Things - Concentrators] defines how to handle architectures containing concentrators.

####Meter
A device possible containing multiple [sensors](#sensor), used in metering applications. Examples: Electricity meter, Water Meter, Heat Meter, Cooling Meter, etc.

####Node

Graphs contain nodes and edges between nodes. In Internet of Things, [sensors](#sensor), [actuators](#actuator), [meters](#meter), devices, gateways, etc., are often depicted as nodes whereas links between [sensors](#sensor) (friendships) are depicted as edges. In abstract terms, it's easier to talk about a Node, rather than list different possible node types ([sensors](#sensor), [actuators](#actuator), [meters](#meter), devices, gateways, etc.). Each Node has a [Node ID](#node-id).  

####Owner
The owner represents the owner a Thing. The owner has a a defined JID (i.e. XMPP communication address). When a Thing is Clamied, the JID for the owner is stored for the Thing.  

####Self-owned Thing
A Thing can register it self as a self-owned thing. In this case, the Thing will be publically available and has its Owner JID equal to the JID for the Thing (or the JID for the concentrator if the Thing is behind a concentrator)    

#### Sensor
Device measuring at least one digital value (0 or 1) or analog value (value with [precision](#precision) and [unit](unit)). Examples: Temperature sensor, pressure sensor, etc. [Sensor](#sensor) values are reported as [fields](#field) during read-out. Each [sensor](#sensor) has a unique [Node ID](#node-id).  

####Thing
Internet of Things basically consists of Things connected to the Internet. Things can be any device, [sensor](#sensor), [actuator](#actuator) etc., that can have an Internet connection.  

####XMPP Client

Application connected to an XMPP network, having a [JID](#jid). Note that [sensors](#sensor), as well as applications requesting [sensor](#sensor) data can be XMPP clients.


## Use Cases

### Thing Registry XMPP Communication

#### Thing registers itself

**Step 1**
The [Thing](#thing) itself a sends an XMPP ``iq`` stanza of type ``set``  with an  ``<register>``  message to the system. The message contains all Tags that are required to be specified when a client wants to claim ownership of the Thing, for example:
```
<iq type='set'
       from='thing@example.org/imc'
       to='discovery.example.org'
       id='1'>
      <register xmlns='urn:xmpp:iot:discovery'>
          <str name='SN' value='394872348732948723'/>
          <str name='MAN' value='www.ktc.se'/>
          <str name='MODEL' value='IMC'/>
          <num name='V' value='1.2'/>
          <str name='KEY' value='4857402340298342'/>
      </register>
</iq>
```

**Step 2**
The system parses the incomming iq stanza request 

**Step 3**  
The system checks the Thing Registry if a corresponding Thing for this Bare JID exists (the JID corresponds to the JID in the ``from`` attribute but without the resource part starting with the last ``/``) , and, if so, whether the [Thing](#thing) is clamied or not (i.e. if it has a defined Owner JID ot not), see the different conditions 3.A, 3.B and 3.C below.

**Condition 3.A** 
If the corresponding [Thing](#thing) does not exist, the system updates the Thing Registry with a meta data record about the new [Thing](#thing). If the attrubute ``self-owned`` is present in the ``<register>`` message, the Thing will be stored as PUBLIC CLAIMED (i.e. with a public flag set to true and with the Owner JID equal to JID of the Thing).The system then sends an XMPP ``iq`` stanza of type ``result``  to the [Thing](#thing), for example:

```
  <iq type='result'
       from='discovery.example.org'
       to='thing@example.org/imc'
       id='1'/>
```

**Condition 3.B**
If the corresponding [Thing](#thing) already exist but is NOT claimed, the system overrides the new registation data in the Thing Registry, including meta tags previously reported but not available in the current ``<register>`` request. The system then sends XMPP ``iq`` stanza of type ``result``  to the [Thing](#thing), for example:

```
  <iq type='result'
       from='discovery.example.org'
       to='thing@example.org/imc'
       id='1'/>     
```

**Condition 3.C**
: If the [Thing](#thing) exist and is already claimed, the system does NOT update the information in the Thing Registry. The system then sends an XMPP ``iq`` stanza of type ``result``  with a ``<clamied>`` message  to the [Thing](#thing), see example below:

```
 <iq type='result'
       from='discovery.example.org'
       to='thing@example.org/imc'
       id='1'>
      <claimed xmlns='urn:xmpp:iot:discovery' jid='owner@example.org'/>
   </iq>            
```

#### Concentrator registers Thing behind concentrator 

**Step 1**
: The [Concentrator](#concentrator) sends an XMPP iq stanza of typewith a register to the system, containing all Tags that are required to be specified when a User wants to clain ownership of the Thing. 

**Step 2**
: The system parses the incomming iq stanza request 

**Step 3**  
: The system checks the Thing Registry if a corresponding record exists for this resource-less JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A, 3.B and 3.C below.

 **Condition 3.A** 
If the corresponding [Thing](#thing) does not exist, the system updates the Thing Registry with a meta data record about the new [Thing](#thing). If the attrubute ``self-owned`` is present in the ``<register>`` message, the Thing will be stored as PUBLIC CLAIMED (i.e. with a public flag set to true and with the Owner JID equal to JID of the concentrator). The system then sends an XMPP iq stanza of type ``<result>``  to the [Thing](#thing), for example:

 ```
  <iq type='result'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='1'/>
 ```
 
 **Condition 3.B**
If the corresponding [Thing](#thing) exist but is NOT claimed, the system overrides the new registation data in the Thing Registry, including meta tags previously reported but not available in the current ``<register>`` request, see example below:

 ```
  <iq type='result'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='1'/>     
 ```
**Condition 3.C**
: If the [Thing](#thing) exist and is already claimed, the system does NOT update the information in the Thing Registry. The system then sends an XMPP ``iq`` stanza of type ``result``  containg a ``<clamied>`` message to the [Concentrator](#concentrator), see example below:

```
 <iq type='result'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='1'>
      <claimed xmlns='urn:xmpp:iot:discovery' jid='owner@example.org'/>
   </iq>            
```

#### Thing unregisters itself

Step 1
:  The [Thing](#thing) itself sends an XMPP ``iq`` stanza of type ``set`` containg a  ``<unregister>``  message to the system, for example:

```
 <iq type='set'
       from='thing@example.org/imc'
       to='discovery.example.org'
       id='10'>
      <unregister xmlns='urn:xmpp:iot:discovery'/>
   </iq>           
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system first removes the Thing from the Thing Registry, if the Thing exists. The system then sends an XMPP iq stanza of type ``result``  to the [Thing](#thing), for example:

```
  <iq type='result'
       from='discovery.example.org'
       to='thing@example.org/imc'
       id='10'/>
```

#### Concentrator unregisters Thing behind concentrator 

Step 1
:  The [Thing](#thing) itself sends an XMPP ``iq`` stanza of type ``result`` containg a ``<unregister>`` message to the system, for example:

```
 <iq type='set'
       from='rack@example.org/plcs'
       to='discovery.example.org'
       id='11'>
      <unregister xmlns='urn:xmpp:iot:discovery'/>
   </iq>           
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system first removes the Thing from the Thing Registry, if the Thing exists. The system then sends an XMPP iq stanza of type ``result``  to the [concentrator](#concentrator), for example:

```
  <iq type='result'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='11'/>
```

#### Owner (to be) claims ownership of Thing

Step 1
:  The [Owner](#owner) (to be) sends an XMPP ``iq`` stanza of type ``set``  containing a ``<mine>`` message to the system.  The message contains all meta data tags of the Thing, as well as a `public` attribute that tells if the thing will be claimed as a private or a private thing (a private thing will NOT be publically available in the Thing Registry after the claim). 
```
 <iq type='set'
       from='owner@example.org/phone'
       to='discovery.example.org'
       id='4'>
      <mine xmlns='urn:xmpp:iot:discovery' public='false'>
          <str name='SN' value='394872348732948723'/>
          <str name='MAN' value='www.ktc.se'/>
          <str name='MODEL' value='IMC'/>
          <num name='V' value='1.2'/>
          <str name='KEY' value='4857402340298342'/>
      </mine>
   </iq>
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system checks the Thing Registry if a corresponding record exists for this JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A, 3.B and 3.C below.

Condition 3.A
: If the [Thing](#thing) exist, and  is not claimed, and has the exactly the same meta data, the system updates the Thing information in the Thing Registry with the Owner JID and the public flag. The system then sends an XMPP ``iq`` stanza of type ``result``  to the [Thing](#thing), see example below:

```
  <iq type='result'
       from='discovery.example.org'
       to='owner@example.org/phone'
       id='4'>
      <claimed xmlns='urn:xmpp:iot:discovery' jid='thing@example.org' public='false'/>
   </iq>                        
```

Condition 3.B 
: If the corresponding [Thing](#thing) does not exist, or if the Thing exist but is already claimed by someone else, the system sends an error response to the [Thing](#thing):

```
   <iq type='error'
       from='discovery.example.org'
       to='owner@example.org/phone'
       id='4'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
             
```

#### Owner (to be) claims ownership of Thing behind a concentrator

Step 1
:  The [Owner](#owner) (to be) sends an XMPP ``iq`` stanza of type ``set``  with an ``<mine>`` message to the system.  The message contains all meta data tags of the Thing, as well as a `public` attribute that tells if the thing will be claimed as a private or a private thing (a private thing will NOT be publically available in the Thing Registry after the claim). 
```
 <iq type='set'
       from='owner@example.org/phone'
       to='discovery.example.org'
       id='4'>
      <mine xmlns='urn:xmpp:iot:discovery' public='false'>
          <str name='SN' value='394872348732948723'/>
          <str name='MAN' value='www.ktc.se'/>
          <str name='MODEL' value='IMC'/>
          <num name='V' value='1.2'/>
          <str name='KEY' value='4857402340298342'/>
      </mine>
   </iq>
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system checks the Thing Registry if a corresponding record exists for this JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A, 3.B and 3.C below.

Condition 3.A
: If the [Thing](#thing) exist, and is not been claimed, and has the exactly the same meta data, the system updates the Thing information in the Thing Registry with the Owner JID and the public flag. The system then sends an XMPP ``iq`` stanza of type ``set`` with a ``claimed`` message to the [Concentrator](#concentrator), see example below:

```
 <iq type='set'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='4'>
      <claimed xmlns='urn:xmpp:iot:discovery' jid='owner@example.org' nodeId='imc1' sourceId='MeteringTopology'/>
   </iq>                      
```

Condition 3.B 
: If the corresponding [Thing](#thing) does not exist, or if the Thing exist bit is already claimed by someone else, the system sends an XMPP ``iq`` stanza of type ``error``  to the [Thing](#thing):

```
   <iq type='error'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='4'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>           
```

#### Owner disowns a Thing

The owner of a Thing can disown the Thing, returning it to a state without an owner (i.e. without a defined Owner JID stored for the Thing)

Step 1
:  The [owner](#owner) sends an XMPP ``iq`` stanza of type ``set``  with an ``<disown>`` message to the system.  
```
 <iq type='set'
       from='owner@example.org/phone'
       to='discovery.example.org'
       id='11'>
      <disown xmlns='urn:xmpp:iot:discovery' jid='thing@example.org'/>
   </iq>          
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system checks the Thing Registry if a corresponding Thing exists for this JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A, 3.B and 3.C below.

Condition 3.A 

```
<iq type='error'
       from='discovery.example.org'
       to='owner@example.org/phone'
       id='11'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>        
```

Condition 3.B 

```
<iq type='error'
       from='discovery.example.org'
       to='owner@example.org/phone'
       id='11'>
      <error type='cancel'>
         <not-allowed xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

Condition 3.B
: If the [Thing](#thing) exist, and is claimed by the owner, the system removes the Owner JID stored for the Thing in the Thing Registry. The system then sends an XMPP ``iq`` stanza of type ``set``  to the [Thing](#thing), see example below:

```
<iq type='set'
       from='discovery.example.org'
       to='thing@example.org/imc'
       id='12'>
      <disowned xmlns='urn:xmpp:iot:discovery'/>
   </iq>                      
```

Step 4
:  The system handles an incomming 'result' from


#### Owner disowns a Thing behind a concentrator

The owner of a Thing can disown a clamied Thing behind a concentrator, returning it to a state without an owner (i.e. without a defined Owner JID stored for the Thing)

Step 1
:  The [Owner](#owner) (to be) sends an XMPP ``iq`` stanza of type ``set``  with an ``<disown>`` message to the system.  
```
 <iq type='set'
       from='owner@example.org/phone'
       to='discovery.example.org'
       id='11'>
      <disown xmlns='urn:xmpp:iot:discovery' jid='rack@example.org/plcs' nodeId='imc1' sourceId='MeteringTopology'/>
   </iq>          
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system checks the Thing Registry if a corresponding Thing exists for this JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A, 3.B and 3.C below.

Condition 3.A
: If the [Thing](#thing) exist, and is claimed by the owner, the system removes the Owner JID stored for the Thing in the Thing Registry. The system then sends an XMPP ``iq`` stanza of type ``set``  with an ``disowned`` message to the [Thing](#thing), see example below:

```
<iq type='set'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='12'>
      <disowned xmlns='urn:xmpp:iot:discovery'/>
   </iq>                      
```
The Thing then sends

Condition 3.B 
: rrr
```
<iq type='error'
       from='discovery.example.org'
       to='owner@example.org/phone'
       id='11'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>        
```

Condition 3.C 

```
<iq type='error'
       from='discovery.example.org'
       to='owner@example.org/phone'
       id='11'>
      <error type='cancel'>
         <not-allowed xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

#### Thing updates its meta data

Step 1
:  The [Thing](#thing) sends XMPP ``iq`` stanza of type ``set``  with an ``<update>`` message to the system.  The message contains meta data tags to update, see example below. Meta data updated in this way will only overwrite tags provided in the request, and leave other tags previously reported as is. To remove a string-valued tag, it should be updated with an empty value. 
```
<iq type='set'
       from='thing@example.org/imc'
       to='discovery.example.org'
       id='8'>
      <update xmlns='urn:xmpp:iot:discovery'>
          <str name='KEY' value=''/>
          <str name='CLASS' value='PLC'/>
          <num name='LON' value='-71.519722'/>
          <num name='LAT' value='-33.008055'/>
      </update>
   </iq>
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system checks the Thing Registry if a corresponding record exists for this resource-less JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A, 3.B and 3.C below.

Condition 3.A
: If the [Thing](#thing) exist and is claimed, the system updates the information in the Thing Registry and then sends an XMPP ``iq`` stanza of type ``result``  to the [Thing](#thing), see example below:

```
<iq type='result'
       from='discovery.example.org'
       to='thing@example.org/imc'
       id='8'/>
                                
```

Condition 3.B 
: If the corresponding [Thing](#thing) does not exist, probably because the owner has removed it from the registry, the system sends an error response to the [Thing](#thing):

```
<iq type='error'
       from='discovery.example.org'
       to='thing@example.org/imc'
       id='8'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

Condition 3.C
: If the corresponding [Thing](#thing) exist but is NOT claimed, the system must not update any meta data, and instead repond with  an XMPP ``iq`` stanza of type ``result``  containing an ``<disowned>`` message to the  [Thing](#thing):

```
<iq type='result'
       from='discovery.example.org'
       to='thing@example.org/imc'
       id='8'>
      <disowned xmlns='urn:xmpp:iot:discovery'/>
   </iq>   
```


#### Concentrator updates meta data for Thing


Step 1
:  The [Concentrator](#concenrator) sends XMPP ``iq`` stanza of type ``set``  with an ``<update>`` message to the system.  The message contains meta data tags to update, as well as the needed identification parameters for the [Thing](#thing), see example below. Meta data updated in this way will only overwrite tags provided in the request, and leave other tags previously reported as is. To remove a string-valued tag, it should be updated with an empty value. 
```
  <iq type='set'
       from='rack@example.org/plcs'
       to='discovery.example.org'
       id='8'>
      <update xmlns='urn:xmpp:iot:discovery' nodeId='imc1' sourceId='MeteringTopology'>
          <str name='KEY' value=''/>
          <str name='CLASS' value='PLC'/>
          <num name='LON' value='-71.519722'/>
          <num name='LAT' value='-33.008055'/>
      </update>
   </iq>
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system checks the Thing Registry if a corresponding record exists for this resource-less JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A, 3.B and 3.C below.

Condition 3.A
: If the [Thing](#thing) exist and is claimed, the system updates the information in the Thing Registry and then sends an XMPP ``iq`` stanza of type ``result``  to the [Thing](#thing), see example below:

```
<iq type='result'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='8'/>
                                
```

Condition 3.B 
: If the corresponding [Thing](#thing) does not exist, probably because the owner has removed it from the registry, the system sends an error response to the [Thing](#thing):

```
<iq type='error'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='8'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

Condition 3.C
: If the corresponding [Thing](#thing) exist but is NOT claimed, the system must not update any meta data, and instead repond with  an XMPP ``iq`` stanza of type ``result``  containing an ``<disowned>`` message to the  [Concentrator](#concentrator):

```
<iq type='result'
       from='discovery.example.org'
       to='rack@example.org/plcs'
       id='8'>
      <disowned xmlns='urn:xmpp:iot:discovery'/>
   </iq>   
```

#### Owner updates meta data for Thing through XMPP

The owner can also update the meta data of one of its claimed things. This use case describes how the system should handle an incomming XMPP message send from an owner JID to update the meta data for thing with a specified JID .

Step 1
:  The [Owner](#thing) sends XMPP ``iq`` stanza of type ``set``  with an ``<update>`` message to the system.  The message contains meta data tags to update, see example below. Meta data updated in this way will only overwrite tags provided in the request, and leave other tags previously reported as is. To remove a string-valued tag, it should be updated with an empty value. 
```
<iq type='set'
       from='owner@example.org/1234'
       to='discovery.example.org'
       id='8'>
      <update xmlns='urn:xmpp:iot:discovery' jid='thing@example.org'>
          <str name='ROOM' value='...'/>
          <str name='APT' value='...'/>
          <str name='BLD' value='...'/>
          <str name='STREET' value='...'/>
          <str name='STREETNR' value='...'/>
          <str name='AREA' value='...'/>
          <str name='CITY' value='...'/>
          <str name='REGION' value='...'/>
          <str name='COUNTRY' value='...'/>
      </update>
   </iq>
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system checks the Thing Registry if a corresponding record exists for this resource-less JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A and 3.B below.

Condition 3.A
: If the [Thing](#thing) exist and is claimed, the system updates the information in the Thing Registry and then sends an XMPP ``iq`` stanza of type ``result``  to the [Thing](#thing), see example below:

```
   <iq type='result'
       from='discovery.example.org'
       to='owner@example.org/1234'
       id='8'/>
                                
```

Condition 3.B 
: If the registered owner of the Thing is not the sender of the current message (i.e. owner is somebody else), or if the thing is not found at all, the system  reports the node as not existing (i.e. not existing among the set of things claimed by the owner). :

```
<iq type='error'
       from='discovery.example.org'
       to='owner@example.org/1234'
       id='8'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

#### Owner updates meta data for Thing behind concentrator through XMPP

The owner can also update the meta data of one of its claimed things behind a concentrator. This use case describes how the system should handle an incomming XMPP message send from an owner JID to update the meta data for thing with a specified Identification properties behind a concentrator with a specified JID.

Step 1
:  The [Owner](#thing) sends XMPP ``iq`` stanza of type ``set``  with an ``<update>`` message to the system.  The message contains meta data tags to update, see example below. Meta data updated in this way will only overwrite tags provided in the request, and leave other tags previously reported as is. To remove a string-valued tag, it should be updated with an empty value. 
```
 <iq type='set'
       from='owner@example.org/1234'
       to='discovery.example.org'
       id='8'>
      <update xmlns='urn:xmpp:iot:discovery' jid='rack@example.org' nodeId='imc1' sourceId='MeteringTopology'>
          <str name='ROOM' value='...'/>
          <str name='APT' value='...'/>
          <str name='BLD' value='...'/>
          <str name='STREET' value='...'/>
          <str name='STREETNR' value='...'/>
          <str name='AREA' value='...'/>
          <str name='CITY' value='...'/>
          <str name='REGION' value='...'/>
          <str name='COUNTRY' value='...'/>
      </update>
   </iq>
```

Step 2
: The system parses the incomming iq stanza request 

Step 3  
: The system checks the Thing Registry if a corresponding record exists for this resource-less JID and, if so, whether the [Thing](#thing) is clamied or not, see the different conditions 3.A and 3.B below.

Condition 3.A
: If the [Thing](#thing) exist and is claimed, the system updates the information in the Thing Registry and then sends an XMPP ``iq`` stanza of type ``result``  to the [Thing](#thing), see example below:

```
   <iq type='result'
       from='discovery.example.org'
       to='owner@example.org/1234'
       id='8'/>
                                
```

Condition 3.B 
: If the registered owner of the Thing is not the sender of the current message (i.e. owner is somebody else), or if the thing is not found at all, the system  reports the node as not existing (i.e. not existing among the set of things claimed by the owner). :

```
<iq type='error'
       from='discovery.example.org'
       to='owner@example.org/1234'
       id='8'>
      <error type='cancel'>
         <item-not-found xmlns='urn:ietf:params:xml:ns:xmpp-stanzas'/>
      </error>
   </iq>
```

#### XMPP client searches for public Things

It is possible for anyone with access to the THing Registru to search for public Things that have been claimed (i.e. has a defined Owner JID), including self-owned thing. Such seraches will NEVER return unclaimed things (i.e. Things with an undefined Owner JID) or Things that have been removed from the Thing Registry.

**Step 1**
The [XMPP Client](#xmpp-client) sends an XMPP ``iq`` stanza of type ``get``  with an ``<search>`` message to the system.  

```
  <iq type='result'
       from='discovery.example.org'
       to='curious@example.org/client'
       id='9'>
      <found xmlns='urn:xmpp:iot:discovery' more='false'>
          <thing owner='owner@example.org' jid='thing@example.org'>
             <str name='SN' value='394872348732948723'/>
             <str name='MAN' value='www.ktc.se'/>
             <str name='MODEL' value='IMC'/>
             <num name='V' value='1.2'/>
             <str name='CLASS' value='PLC'/>
             <num name='LON' value='-71.519722'/>
             <num name='LAT' value='-33.008055'/>
          </thing>
          ...
      </found>
   </iq>
```

**Step 2**
The system parses the incomming iq stanza request 

**Step 3**  
The system checks the Thing Registry and returns a number of ``found`` messages with search result. The flag ```more`` indicates if more messages will be sent or not.

```
 <iq type='result'
       from='discovery.example.org'
       to='curious@example.org/client'
       id='9'>
      <found xmlns='urn:xmpp:iot:discovery' more='false'>
          <thing owner='owner@example.org' jid='rack@example.org' nodeId='imc1' sourceId='MeteringTopology'>
             <str name='SN' value='394872348732948723'/>
             <str name='MAN' value='www.ktc.se'/>
             <str name='MODEL' value='IMC'/>
             <num name='V' value='1.2'/>
             <str name='CLASS' value='PLC'/>
             <num name='LON' value='-71.519722'/>
             <num name='LAT' value='-33.008055'/>
          </thing>
          ...
      </found>
   </iq>
```

### Provisioning Server XMPP Communication

#### Thing checks friendship

#### Thing checks read rule

#### Thing checks control rule

#### Provisioning server removes friendship

#### Provisioning server recommends friendship

#### Provisioning server clears device cache

#### Device (or service) requests a device (or service) token

If you want to assign a particular device (or service some specific privileges regardless of the JID it uses to perform the action, one can let the device (or service) request a token from the provisioning server. When requesting a token, the device (or service) submitts the public part of the X.509 Certificate for the device (or service).

Step 1
:  The [device](#device) (or [service](#service)) sends an XMPP ``iq`` stanza of type ``get``  with an ``<getToken>`` message to the system.  The message contains the public part of the X.509 Certificate for the device.

```
   <iq type='get'
       from='device@example.org/device'
       to='provisioning.example.org'
       id='4'>
      <getToken xmlns='urn:xmpp:iot:provisioning'>BASE-64 ENCODED PUBLIC X.509 CERTIFICATE</getToken>
   </iq>
```

**Step 2**
The system parses the incomming iq stanza request 

**Step 3**  
The system creates a challange for the X509 Certificate and stores the challange and the  X509 Certificate togther with the request sequence number in a memory cache. 
>**Note: **
>The server must retain the challenge in the memory cache for at least one minute before assuming the challenge will go unresponded. 

**Step 4**
The system first encrypts the Challange using the public key of the certificate and then base64 encoded the result.

**Step 5**
The system sends an XMPP ``iq`` stanza of type ``result``  with an ``<getTokenChallenge>`` message back to the [device](#device) (or [service](#service)):

```
<iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='4'>
      <getTokenChallenge xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED ENCRYPTED CHALLENGE</getTokenChallenge>
   </iq>
```

**Step 6**
The  [device](#device) (or [service](#service)) base64 decodes the incoming data in the ``<getTokenChallenge>`` and then decrypts the data using the private key of the certificate. Then, the  [device](#device) (or [service](#service)) sends a new XMPP ``iq`` stanza of type ``get``  with an ``<getTokenChallengeResponse>`` message containg the result :

```
  <iq type='get'
       from='device@example.org/device'
       to='provisioning.example.org'
       id='5'>
      <getTokenChallengeResponse xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED RESULT</getTokenChallengeResponse>
   </iq>
```

**Step 7**
The system parses the incomming iq stanza request 

**Step 8**
The system checks if the incoming data in the message, corresponds to the stored challenge for the certificate, see the dirrent condition 9.A, 9.B and 9.C below. 

**Condition 8.A**
If the incoming data is correct, the system computes a token for the X509 Certificate and then stores a Token Data object (containg the Token and the X509 Certificate)  in the system. The system then sends a XMPP ``iq`` stanza of type ``result``  with an ``<getTokenResponse>`` message to the  [device](#device) (or [service](#service)), which contains the Token string:

```
 <iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='5'>
      <getTokenResponse xmlns='urn:xmpp:iot:provisioning' token='TOKEN'/>
   </iq>
```

**Condition 8.B**
If the incoming data is wrong, the system then sends a new XMPP ``iq`` stanza of type ``error``  with an ``<bad-request>`` message to the  [device](#device) (or [service](#service)):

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

**Condition 8.C**
If the sequence number identifying the challenge is not found on the system, the system returns a XMPP ``iq`` stanza of type ``error``  with an ``<item-not-found>`` message to the [device](#device) (or [service](#service)):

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

#### Provisioning Server sends a token challenge 

For reasons the Provisioning Server (system) determines, it can challenge the use of a token in any of the requests made to it. This is done by sending an XMPP ``iq`` stanza of type ``get``  with an ``<tokenChallenge>`` message to the party sending the token.

> **Note: ** 
> When a Provisioning Server wants to challange multiple tokens, separate tpken challanges are sent, one for each token being challanges.

**Step 1**
The system sends an XMPP ``iq`` stanza of type ``get``  with an ``<tokenChallenge>`` message to the party sending the token, e.g. a device:

```
<iq type='result'
       from='provisioning.example.org'
       to='device@example.org/device'
       id='4'>
      <getTokenChallenge xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED ENCRYPTED CHALLENGE</getTokenChallenge>
   </iq>
```

**Step 2**
The device base64 decodes the incoming data in the ``<tokenChallenge>`` and then decrypts the data using the private key of the certificate. Then, the device then sends a new XMPP ``iq`` stanza of type ``result``  with an ``<tokenChallengeResponse>`` message containg the result :

```
  <iq type='get'
       from='device@example.org/device'
       to='provisioning.example.org'
       id='5'>
      <tokenChallengeResponse xmlns='urn:xmpp:iot:provisioning' seqnr='1'>BASE-64 ENCODED RESULT</tokenChallengeResponse>
   </iq>


#### Service requests a user token

#### Service sends a user logged in message

#### ?? Service checks user privilege ??

#### ?? Service dowloads all user privileges ??

### Portal 

#### Owner logs in 

#### Owner (to be) claims a Thing

#### Owner lists claimed Things

#### Owner views Thing properties

#### Owner views edits Thing

#### Owner disowns Thing

#### Owner views read rules for Thing

#### Owner edit read rules for Thing

#### Owner views control rules for Thing

#### Owner edit control rules for Thing

#### Owner read fields from a Thing

#### Vendor logs in 

#### ???

[//]: # ( )

[XEP-0323 Internet of Things - Sensor Data]: <https://xmpp.org/extensions/xep-0323.html>

[XEP-0324 Internet of Things - Provisioning]: <https://xmpp.org/extensions/xep-0324.html>

[XEP-0326 Internet of Things - Concentrators]: <https://xmpp.org/extensions/xep-0326.html>

