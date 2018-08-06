The Command Service portion of the interface generates commands for another system to handle. This portion sends out something in order to query for statuses from each and any of the systems handled by the interface.

This java document holds the basic message format for system-level messages detailing control commands such as restart, stop, and report, which are used to get individual agents to fulfill system level needs. Message details contained in this code are the source of the message, destination of the message, and contents of the message.  

This java document consists of various set and get methods as well as true/false boolean methods that will aid the system in understanding all of the information sent through the system to be processed. 

***

The testing class is as follows:    


![CommandService.java Test Code](/Users/laurenniesz/Desktop/Tepf/Command Service Code.png)