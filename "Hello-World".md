Below are the main methods for the Hello World Input program and the Hello World Output program. It shows the minimum amount of code for something to work in our architecture.



**Hello World Input:**


public static void main(String[] args)


	{
		Configuration config = new Configuration(args);

		HelloWorldInput tester = new HelloWorldInput(config);

		tester.run();
	}

**Hello World Output:**


public static void main(String[] args)

	{
		Configuration config = new Configuration(args);

		HelloWorldOutput tester = new HelloWorldOutput(config);

		tester.run();

	}
