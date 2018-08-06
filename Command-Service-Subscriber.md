This java document takes in the message that is inputted. The message is taken in as a string and the Subscriber reconfigures it to an object and breaks it up in parameters in order to execute. This program will then send the message to the [Publisher](https://github.com/wtepfenhart/Devdas/wiki/CommandServicePublisher.java) in order for the message to be pushed out. 

The test method is as follows:
```
public static void main(String[] args)
    {
        @SuppressWarnings("unused")
        CommandServiceSubscriber cmdReciever;
        Configuration config = new Configuration(args);
        cmdReciever = new CommandServiceSubscriber(config, "Testing");
    }
```