# HelloWorld Input


Steps on how to start a full HelloWorld program in the Devdas Core. 


***


## #1


This first step contains the important setup steps for the program. It is important to include the commandservice package. Furthermore, the Configuration class must be imported.



```Java
package commandservice;

import java.util.Scanner;
import devdas.Configuration;
```



***


## #2


There are two virtual methods that must be edited for user's proper usage of this basic program.


### A. initializeAgentReactions()


In this method, there will be no parameters being that this is for the Input for HelloWorld. This method does not respond given that it is not intended to receive any messages; it is meant to be a direct interface.


```Java
public void initializeAgentReactions()
	{
	}
```


### B. agentActivity()


In this method, there will be various items that the user must input being that this is what will be called repeatedly by the Devdas run method. This is a preliminary set of actions where mainly surface-level functionality is executed.


```Java
	public void agentActivity() {
		System.out.print("Enter string to send: ");
		String msg = scanner.nextLine();
		AgentMessage a = new AgentMessage();
		a.addParam("Subject",msg);
		a.setTopic("Announcement");
		sendAgentMessage(a.getRoute(),a);
	}
```


***


## #3


This is the main method for the HelloWorld Input program:


```Java
public static void main(String[] args)
	{
		Configuration config = new Configuration(args);
		HelloWorldInput tester = new HelloWorldInput(config);
		tester.run();
	}
```



***



# HelloWorld Output


Continuation on steps to start a full HelloWorld program in the Devdas Core. 


***


## #1


This first step contains the important setup steps for the program. It is important to include the commandservice package. Furthermore, the Configuration class must be imported.



```Java
package commandservice;

import devdas.Configuration;
```



***


## #2


The next step in creating a HelloWorld Output program is to indicate which route in RabbitMQ is to be where this program will respond to. This class responds with a message with the indicated route. This agent assigns a route, but is not aware of how the route is created.

```Java
public class Say implements AgentReaction{

		/**
		 * Default Constructor
		 */
		public Say() {

		}

		/**
		 * Simple print line to a console
		 */
		public void execute(AgentMessage cmd) {
			System.out.println(cmd.getParam("Subject"));
		}
	}
```


***


## #3

There are two virtual methods that must be edited for user's proper usage of this basic program.


### A. initializeAgentReactions()


In this method, the program will creates the agent reaction from the agent reaction and assigns a route given the agent reaction. In this example, the agent reaction is Say() and the route assigned is "Announcement." 

```Java
public void initializeAgentReactions()
	{
		agentInterests.add("Announcement");
		agentReactions.put("Announcement", new Say());
	}
```


### B. agentActivity()


This method, in the Output scenario, does nothing but sleep for 10 milliseconds at a time. 


```Java
	public void agentActivity() {
		try {
			Thread.sleep(10);
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
```



***


## #4


This is the main method for the HelloWorld Output program:


```Java
public static void main(String[] args)
	{
		Configuration config = new Configuration(args);
		HelloWorldOutput tester = new HelloWorldOutput(config);
		tester.run();
	}
```