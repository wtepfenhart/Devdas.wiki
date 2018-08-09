## Devdas?

Devdas is a Hindi/Sanskrit word meaning “Servant of God.” This interface will “serve” as a way to add new things to an agent in a more transparent way. It is an integration of high-level architectural elements for an intelligent agent. The program uses message broker, RabbitMQ, in order to transfer messages from one system to another.

This interface is written in Java and Python.

## Table of Contents
* Exchange
* Routing
* Log
* [Command Service](https://github.com/wtepfenhart/Devdas/wiki/Command-Service)   
* How to Use Devdas
* Contributors

### Exchange
The Exchange portion of the interface broadcasts messages and any agent interested in receiving this broadcast may access and receive the message.

### Routing
The Routing portion of the interface handles the specificities on the location that the message shall be routed to.

### Log
The Log portion of the interface logs the details of the interface operations. There shall be an option to turn on or off this portion. There shall also be an option to have this portion still running in the background. The logs may contain high-level or low-level details, depending on preference.

### Command Service
The Command Service portion of the interface generates commands for another system to handle. This portion sends out something in order to query for statuses from each and any of the systems handled by the interface.

## How to Use Devdas   
### Generic Program   
_Our "Hello, World"_   
The generic program is an example of the most minimal amount of code for something to be accessible and usable in the Devdas architecture. This most basic program was created to show the working parts of Devdas- the ability to use a Subscriber in order to take in the data retrieved, and then the ability to push out the given data using a Publisher. 

-insert newly edited generic program code here-



## Contributors
William Tepfenhart   

Brandon Johnson   

Lauren Niesz