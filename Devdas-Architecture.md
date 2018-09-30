The Devdas system is an integration platform of high-level architectural elements that can work together to enable the delivery of an intelligent agent. It has built into it mechanisms to add new capabilities or extend existing capabilities to enable the system to better serve the user. It provides a framework in which components, in the form of individual specialized intelligent agents, can share information and allow each to contribute to the overall functionality of the agent. The purpose of the Devdas system is to incrementally create a generalized intelligence capable of responding to a broad base of external events.

Devdas uses a message broker, RabbitMQ, in order to transfer messages from one component agent to another based on: direct messaging, topic based messaging, and broadcasting. One can divide the architecture into five major classes of components: system components, input components, output components, control components, and the skill components.

![Core Architecture](https://github.com/wtepfenhart/Images/blob/master/DevdasCore/Core%20Architecture.png)

The figure below shows how the basic system management components are related. The SystemLogger component implements the Logger interface. It has no connection from it to the rest of the system. All other components talk to it. The SystemManager and SystemMonitor components both implement the SystemRecieve interface while utilizing the SystemPublish interface to interact with the system.
![System Component Architecture](https://github.com/wtepfenhart/Images/blob/master/DevdasCore/Devdas%20System%20Components%20Architecture.png)
 
The figure below shows the 'potential' design of the skill components. At the core is the abstract base class, DevdasCore. Actually the name for this base class took a long time to finalize and the fight was between GenericAgent, DevdasAbstractMain, or DevdasBaseMain. So none of them won.

![](https://github.com/wtepfenhart/Images/blob/master/DevdasCore/Devdas%20Skills.png)

 [[STTAgent|SpeechToText]] | [[GUIAgent|GUI]] |  [[TTSAgent|TextToSpeech]] |  [[VisionAgent|FaceRecognition]] |  [[DatastoreAgent|DBMS]] |  [[IntentAgent|TextToIntent]]

The initial design for DevdasCore is shown in the figure below. The main concept is that it provides all of the system level functionality that is necessary for a skill components to fit into the main architecture:
* Responding to system level control messages
* Responding to messages of a functional nature
* Logging state changes and error messages into a common log file
* Connecting to RabbitMQ
* Providing a uniform message format across components for system, functional, and logging messages.

![DevdasBaseMain](https://github.com/wtepfenhart/Images/blob/master/DevdasCore/Devdas%20Main.png)