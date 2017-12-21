# How to create a command using the Command Api?

There is an example of how to create a command:

`

Command command = new Command(name, new CommandExecutor() {
			
	public void run(CommandInfo info) {
		Player player = info.getExecutor();
		String command = info.getName();
	}
});
		
CommandRegister.register(command);

`