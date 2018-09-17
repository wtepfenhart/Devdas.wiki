Within the CommandService structure there are command processors, which are individual classes that rely on a Command pattern to allow a program some level of functionality when processing and executing commands. 
When a program receives a command through its CommandServiceSubscriber,  these processors attempt to process the command and subsequently determine the success or failure of its execution. There are two types of command processors: SystemCommandProcessors and OperationalCommandProcessors; both allow a program to process various commands.

***

## Command Execution
_Command execution can be successful or it can be unsuccessful (failure)._

**Successful:** a success response, as well as any required explanation/information, shall be pushed through the program's CommandServicePublisher.


**Failure:** an error response, as well as an appropriate explanation of the failure, shall be pushed through the program's CommandServicePublisher. 

***

## Command Processors
_Each command processor description includes the respective method called upon. All methods, unless otherwise noted, will throw an Exception to the respective command processor when necessary._

### PerformStart
* Invokes the start() method.
* The start() method effectively starts the program by allowing the program's command processors to handle commands as well as allowing the CommandServicePublisher and LogPublisher to send messages back to the client. 
* This method shall only start a program that has not started, and should throw an Exception if a client tries to start a program that has already started. 
* A program that has started can be stopped by using a PerformStopCommandProcessor.


### PerformStop 
* Invokes the stop() method.
* The stop() method will allow an individual program to safely terminate and/or perform any necessary clean-up upon termination. 
* This may be used if a program is no longer required to be running or processing commands, so as to free up resources. 
* This method shall only stop a program that has not stopped, and should throw an Exception if a client tries to stop a program that has already stopped. 
* A program that is stopped can be restarted by using a PerformStartCommandProcessor.


### PerformExit
* Invokes the exit() method.
* The exit() method will terminate the program environment without clean-up (abnormally). 
* This may be used if a critical error occurs within a program or multiple programs, which may require a full-scale shut down of the program environment. 
* Once a program exits, the environment must rerun. 
* This method should allow the client to exit regardless of the state of the program.
* The exit() method terminates the program environment, other operations in the environment will terminate as well.


### PerformPause
* Invokes the pause() method.


### PerformResume
* Invokes the resume() method.


### PerformStatus 
* Invokes the status(String) method for a single processor.
* The status(String) method shall check to see if a processor exists for a given String and return the current state of the individual processor, as well as its condition defined by the String. 
* The state of a processor refers to the Thread state, whereas the condition will refer to whether the state is alive, interrupted, or dead. 
* This shall be used to communicate to a subsequent program or processor about the current status of a particular processor's execution.
* This method shall throw an Exception if there is no processor defined by the String.


### PerformReport
* Invokes the report() method.
* The report() method shall return the current state of the program itself. 
* The state of a program refers to whether or not the program is running (i.e., has not been stopped). 
* This shall be used to alert a second program or a processor that the program cannot execute because there are no resources allocated for the particular program. 
* The report() command shall be able to return to the client regardless of the state of the program.


### PerformLog
* Invokes the log() method.