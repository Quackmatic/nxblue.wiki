# The `Command` class

The `Command` class is a simple way of representing information about a command (or any status update from the PC to the NXT, or from the NXT to the PC) in a way that it can easily be transferred over the Bluetooth communication without needing to mess around with splitting strings every time.

## The Concept

Imagine you wanted to give a simple instruction to an NXT robot, instructing it to move 10 centimetres in the north direction (this isn't how it would work in the actual warehouse, but let's take it as an example). This information could be represented using three pieces of information:

* The command name; for example, `move`.
* Which direction the NXT robot travels in. This could be represented as a String `"forward"`.
* How far the robot should travel in that direction - this might be represented as an integer, `10`.

This is simple enough to store in Java, but might get messy when you try to transfer this information over the network. It would normally mean you'd need to do a lot of `.split()` or `.substring()` to get the information out. The `Command` class makes it easy to put all of this info together.

## The Code

### Sending Commands

If we want to represent this information using the `Command` class in Java, we can do the following:

```java
Command moveCommand = new Command("move");
moveCommand.setString("direction", "forward");
moveCommand.setInteger("distance", 10);

socket.sendCommand(moveCommand);
// see the example code for how to get socket (a BluetoothNXTSocket object)
```

As you can see, the command name is specified in the constructor for `Command` and then the parameters are added afterward.

### Receiving Commands

The code on the receiving end is equally simple. The bluetooth system is event-based, so in your `onCommandReceived` method on the NXT side, you could write something like this:

```java
public void onCommandReceived(Socket socket, Command command) {
	if(commandName.equals("move")) {
		String direction = command.getString("direction");
		int distance = command.getInteger("distance");
		
		robot.move(direction, distance);
	}
}
```

As you can see, if you used `setString` to add a string to a command, you can use `getString` to get the exact same string out - the same goes for things like integers, doubles, booleans, etc. The data is all received *exactly* as it is sent, so you can send your commands or data across the network without needing to mess around with string parsing.

### Receiving Data from Multiple NXT bricks

Sometimes it might be necessary to manage received data coming in from multiple bricks at once. Luckily, if you have a `SocketListener` listening to any `NXTSocket`-based class (such a `BluetoothNXTSocket` which you will probably be using) then the `socket` object passed to the event handler will implement `NXTSocket`. This means you can write code like this to get the name of the NXT brick which sent the data.

```java
public void onCommandReceived(Socket socket, Command command) {
	NXTSocket nxtSocket = (NXTSocket)socket;
	String nameOfNxt = nxtSocket.getName();
	
	String nameOfCommand = command.getCommandName();
	
	System.out.println(nameOfNxt + " sent command: " + nameOfCommand);
}
```

## Overall..

The `Command` class is literally just a way of representing data, which makes it simple to read and write information, and to transfer it over a Bluetooth connection.