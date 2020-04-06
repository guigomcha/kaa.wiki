2. What is Kaa
2.1 Concept of Endpoint
2.2 Integration of protocols


1 Node-Red

Node-RED was originally developed by IBM but was later signed over to the JS Foundation and is available under Apache 2.0 license. Node-RED is an Actor based architecture that uses Flow-based programming to wire together hardware devices, API’s and online services. Node-RED offers rapid prototyping, unique integration of social network injections, event-driven templates and real-time interaction with physical devices.
Node-RED uses common network protocols such as WebSockets, TCP and MQTT. Node-RED offers support for implementation of Bcryptjs and AES encryption methods for communication.

1.1 Architecture
Node-RED is built on top of Node.js and Google's V-8 JavaScript engine. Node-RED has the following features such as being eventdriven, having a non-blocking model, single-threaded event queues and NPM. NPM is a JavaScript package manager used for downloading modules and allows for integration of other modules in the browser UI.

The browser UI is a visual representation of a flow where drag and drop node templates can be wired together. Each node template is a pre-built set of JavaScript code which is designed to perform specific functions according to user defined values or device functionality. The node templates are stored in the node palette which is divided into defined groups such as input, output or function. Input and output nodes can vary from injections to connection types such as TCP, WebSockets or MQTT. Function nodes allow for user defined functions, switches, delays and triggers for interaction between output and input nodes. The browser UI also acts as execution and committing point for flows to the runtime.

2 Kaa 

Kaa is an open-source platform designed for building end-to-end IoT solutions and is administered by KaaIoT Technologies and Cybervision Inc. It is an Apache based platform which uses a web page GUI for data delivery schema creation, endpoint SDK generation and provides support for multi-tenancy on servers. The architecture used in Kaa is based on both the three and four-layer SOA. This means that it is both possible to interact with endpoints via gateway-devices as well as directly address them through the Kaa server. Kaa supports endpoint SDK implementation for development languages such as C++, C and Java. Kaa is transport-agonistic and offers support of a wide-range of network protocols for instance HTTP, CoAP, WebSockets, TCP and IBM's asynchronous publish/subscribe protocol called Message Queue Telemetry Transport (MQTT). Kaa uses RSA and AES encryption methods for relevant network protocols. 

2.1 Architecture

A server running the Kaa platform is called a Kaa Node which consists of three services: Control, Operations and Bootstrap services (see Figure 2.3). Kaa Nodes can also be combined to form a Kaa cluster using Apache ZooKeeper and a database [14]. The Control service is responsible for managing the overall system data, the web user interface and sending notifications to the operation service. The control service is also responsible for communication with ZooKeeper. ZooKeeper provides the control service with information about available operation services. When Kaa Nodes are running in a cluster, one node’s control service is set as active and the others are set in standby mode. If the active service become unresponsive, ZooKeeper appoints and notifies another available Nodes control service to become the new active service. Page 9 The operation service is responsible for concurrently communicating with multiple endpoints. Its primary task is to handle and process data from endpoint devices, such as registration requests and taking care of notification delivery.
 
The Bootstrap service is used to direct endpoints to the relevant operation service as well as providing information about connection parameters. 


2.2 Components of Kaa-SDK

The key concept of Kaa is the endpoint SDK which is a library that provides communication, authentication, data marshalling and encryption services. The endpoint SDK is generated on the server and then embedded into an application or a device. The endpoint SDK is generated together with a user defined or a Common Type (CT) schema for data delivery. Schemas used in Kaa are based on the Apache Avro format and identified by using a uniquely Fully Qualified Name (FQN). Each schema is a representation of expected data types based upon Avro primitive types, version type and FQN. Schemas and CT are stored in a server-based repository which is called Common Type Library (CTL) that allows for reusability and version control. Kaa Events subsystem based in the endpoint SDK is used to generate realtime events on the endpoint such as sending or receiving. Each event is based on a particular event class (EC) which use a defined CT for data delivery. EC are grouped into event class families (ECF) and registered within the Kaa tenant. The Kaa Events functionality can be accessed using the ECF factory together with specific ECF objects and relevant listeners.

3 A comparative overview of Kaa and Node-RED attributes 

Kaa and Node-Red use fundamentally different architecture types which results in different solutions for device discovery methods. These discovery methods are a key factor to limitations on development options such as programming languages, supported communication protocols, profiling options and levels of encryption. A general overview of the fundamental differences and attributes of each platform is exhibited in the next table.

A comparative summary of Kaa and Node-RED attributes

	               Kaa                                 Node-RED
Architecture	       SOA                                 Actor
GUI/Dashboard	       Yes                                 Yes
Discovery	       Embedding Endpoint	           None
Development Language   C++/C/Java	                   JavaScript
Encryption	       RSA, AES                            Bcryptjs & AES
Communication 	       HTTP, CoAP, MQTT, WebSockets, TCP   MQTT, WebSockets, TCP
protocols
Profile and Grouping   Yes                                 No
* Not default user implementation		


