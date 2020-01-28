# Smart Objects and their functionalities

Smart Objects are objects that are equipped with location and communication technologies and are integrated into a communication network, the Internet of Things (IoT).
These objects can collect, store and process data and interact with other objects, systems, or people, and can be embedded or pinned to other objects. Furthermore, data can be collected via localization and sensors, as well as decision and control functions via actuators be carried out.

The functionalities of the Smart Object are as follows:
1.    Real-time data collection within operational processes
2.    Decentralized information processing and decision-making
3.    Performing complete business processes on your own
This allows various added value sines to be created, such as supporting people with intuitive devices and novel cyberphysical services or providing additional information about processes at shorter intervals through digital data processing.
IoT Architektur
IoT architecture comprises a collection follows of:
* physical objects
* sensors
* cloud services
* developers
* actuators
* communication layers
* users
* business layers
* IoT protocols

# IoT Architecture

Because of the wide domain of internet objects, there is no single consensus on IoT architecture, which is universally agreed. The following graphic shows a general reference architecture according to Bauer.


![Architecture](https://user-images.githubusercontent.com/58443810/72635035-26dccb00-395c-11ea-992e-b3c045ba6c21.png)

Bauer et al. 2013 [Source](https://link.springer.com/chapter/10.1007/978-3-642-40403-0_7)

For this use case, the overall view is not elaborated, but reduced to the 4-tier architecture. The next graphic shows the IoT Architecture with its different layers:

![4-Tier-Architecture](https://user-images.githubusercontent.com/58443810/73257943-f818ed00-41c4-11ea-8936-de4a0cc9764a.png)

Burhan et al. 2018 [Source](https://www.mdpi.com/1424-8220/18/9/2796/htm)

# IoT Communication Protocols

To present the IoT architecture overall, the theoretical basics of protocols for IoT communication follow. The following picture shows which different communication protocols exist.

![Kommunikationsprotokolle](https://user-images.githubusercontent.com/58443810/72634973-09a7fc80-395c-11ea-98c9-162bd12da345.png)

Educba [Source](https://www.educba.com/iot-communication-protocol/)

**Coomunication protocols:**
is an agreement under which the data transfer between two or more parties takes place.

**WI-FI**
allows you to connect your devices (e.g. laptops & smartphones) to the Internet without cables
Wölwer (2018)[Source](https://praxistipps.chip.de/was-ist-wifi-wlan-einfach-erklaert_41212)

**Bluetooth**
is a special method of transmitting data over the radio. This eliminates the need for a cable connection between two devices. Bluetooth can transfer any kind of data, including music.
Aschermann (2019)[Source](https://praxistipps.chip.de/was-ist-wifi-wlan-einfach-erklaert_41212)

**Satellite Communications**
enable data to be sent and received anytime, anywhere, including on board ships, aircraft and remote regions with a lack of or poor Internet connectivity.
Wutz [Source] (https://www.iis.fraunhofer.de/de/ff/kom/satkom.html)


**NFC/RFID**
NFC stands for Near Field  Communication and is based on radio-frequency identification (RFID) technology. Behind this is a radio technology that enables the communication of devices over a short distance to each other. The communication takes place contactless. The difference between the two techniques is the sending/receiving of data. While NFC allows both devices to send and receive data, RFID can only communicate in one direction.
Kluczniok et al. (2018)[Source](https://www.netzwelt.de/nfc/index.html)

In order to apply the 4-tier architecture, the data flow was first mapped. By mapping the data flow, the transfer of data from a measuring instrument to a memory or an evaluation device is understood without manual activity.


This 4 -Tier- architecture has been applied to our IoT platform as follows.

BILD

Read from bottom to top, the architecture begins with the Perception Layer, also called Physical Layer of Wireless IoT. It is about connecting all types of physical things/objects/devices to the Internet. According to our platform, this layer contains the refrigerator, the food processor, router and a mobile device. This is due to the fact that there is no direct connection between the devices. The devices are only connected to the
platform. This is followed by the Network Layer. This layer is responsible for communicating or transferring data. Therefore, the WIFI or 4G is listed here. This transfer takes place via the middleware - here called Middleware Layer. This layer is designed to mediate between applications in such a way that the complexity of these applications and their infrastructure is hidden. For this use case, this means that it is the platform itself. A middleware concept is divided into the three areas of application, service and platform. In this case, the app is seen on the mobile phone or the food processor. They use the services provided by the devices themselves connected via our platform. Finally, the Application Layer, whose job is to provide application services with appropriate data structures and logs, follows. This is represented by the COOME app.
