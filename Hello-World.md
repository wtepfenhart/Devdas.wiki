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
