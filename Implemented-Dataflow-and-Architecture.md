In order to apply the 4-tier architecture, the data flow was first mapped. By mapping the data flow, the transfer of data from a measuring instrument to a memory or an evaluation device is understood without manual activity. 

## Dataflow
![Data Flow](https://user-images.githubusercontent.com/58443810/73267162-bdb94b00-41d8-11ea-8b71-b6d3613b495a.png)

## 4 - Tier architecture

This 4 - Tier architecture has been applied to our IoT platform as follows.


![IoT Architecture](https://user-images.githubusercontent.com/58443810/73267070-92366080-41d8-11ea-9dc3-7d299fd786a3.png)

Read from bottom to top, the architecture begins with the **Perception Layer**, also called Physical Layer of Wireless IoT. It is about connecting all types of physical things/objects/devices to the Internet. According to our platform, this layer contains the refrigerator, the food processor, router and a mobile device. This is due to the fact that there is no direct connection between the devices. The devices are only connected to the
platform. 

This is followed by the **Network Layer**. This layer is responsible for communicating or transferring data. Therefore, the WIFI or 4G is listed here. 

This transfer takes place via the middleware - here called **Middleware Layer**. This layer is designed to mediate between applications in such a way that the complexity of these applications and their infrastructure is hidden. For this use case, this means that it is the platform itself. A middleware concept is divided into the three areas of application, service and platform. In this case, the app is seen on the mobile phone or the food processor. They use the services provided by the devices themselves connected via our platform. 

Finally, the **Application Layer**, whose job is to provide application services with appropriate data structures and logs, follows. This is represented by the COOME app. Furthermore, the architecture is supported with a data exchange of request/response based on REST. Data transport is sporadic because this architecture is event-based and the network topology is regarded as a star topology.