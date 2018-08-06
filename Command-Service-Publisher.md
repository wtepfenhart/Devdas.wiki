This java document processes the output of the message and prints out an object (converted using a ToString()) from the [Subscriber](https://github.com/wtepfenhart/Devdas/wiki/Command-Service-Subscriber.java) program, which is the intended message output. 

The testing method is as follows:

```
    public static void main(String[] args) throws InterruptedException
    {
        CommandServicePublisher cmdSender;
        Configuration config = new Configuration(args);
        cmdSender = new CommandServicePublisher(config, "Testing");
        
        //Send first command (as JSONObject)
        cmdSender.start();
        JSONObject first = new JSONObject();
        	first.put("Command", "First");
        cmdSender.setMessage(first);

        //Change exchange
        cmdSender = new CommandServicePublisher(config, "Intention");
        cmdSender.start();
        
        //Send second message (as JSON String)
        JSONObject speak = new JSONObject();
        	speak.put("Command", "Speak");
        cmdSender.setMessage(speak.toJSONString());
        	speak.put("Explanation", "Second message to send");
        cmdSender.setMessage(speak.toJSONString());
	
        //Allow user interaction
        Scanner scanner = new Scanner(System.in);
        System.out.println("Awaiting new messages from user: ");
            String msg = "\"Command\":\"" + scanner.nextLine() + "\"";
        cmdSender.setMessage(msg);
            msg = "\"Response\":\"" + scanner.nextLine() + "\"";
        cmdSender.setMessage(msg);
        
        //Terminate
        sleep(10);
        cmdSender.setRunning(false);
        scanner.close();
    }
```