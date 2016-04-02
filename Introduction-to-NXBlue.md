This document gives you a brief run-down of how the library works. NXBlue is quite a small library so this covers most of its available functionality.

## The `Socket` interface

The `Socket` interface defines a class which supports the sending and receiving of data over some form of network using an event-based system. Sending and receiving data is done via the [[Command|What-is-the-Command-class?]] class - any data sent must be contained within this class. Objects which implement the `SocketListener` interface can add themselves as a *listener* to a socket. When a socket receives data over the network, every object that has added itself as a listener to the socket will receive an event (in the form of the `onCommandReceived` event). Additionally, when the socket connects or disconnects, the listeners will receive the `onConnect` and `onDisconnect` event methods. All of these event methods are passed a reference to the socket which fired the event, which allows one listener to listen to multiple sockets (eg. if multiple Mindstorms NXT bricks are to be controlled at once).

**Important**: Ensure that you import the `uk.tomgalvin.nxblue.Socket` interface, and **not** the `java.net.Socket` class, as the two serve different purposes and are not compatible.

## The `NXTSocket` interface

This interface extends the `Socket` interface with two additional methods, allowing you to get the name and MAC address (ID) of the NXT brick that you are talking to. If the code is running on the PC, then the `Socket` that you're using will *always* implement the `NXTSocket` interface, allowing you to deduce exactly which NXT sent the command you just received (see the documentation on the `Command` class for an example of how to do this).

# For the PC side

## The `BluetoothNXTManager` class

The `BluetoothNXTManager` class is used to control everything about Bluetooth communication from the PC side. The system is loosely based on the client-server model. Somewhat counterintuitively in this scenario, the NXTs act as (single-client) servers, and the PC acts as a client - this is because the NXT is waiting for connections from the PC, whereas the PC initiates the connection at will. Hence, the initiation of a Bluetooth link is only ever done on the PC side.

To initiate a Bluetooth connection, you need to first get a list of all the NXT bricks visible to the PC. This can be done using the following code:

```java
BluetoothNXTManager manager = new BluetoothNXTManager();
NXTInfo[] local = manager.getAllNXTs();
```

The `NXTInfo` represents info about an NXT brick, including its friendly name (eg. *Ultron*) and its MAC address (the hexadecimal code) and is needed to actually connect to an NXT. You can enumerate through the `NXTInfo[]` array to find the NXT brick that you wish to initiate a connection to, or use it to populate a GUI to allow the user to select the NXT brick that you want to communicate with. Alternatively, you can specify the name and MAC address of the brick directly:

```java
NXTInfo nxt = manager.getNXT("Ultron", "00:16:53:1B:59:4D");
```

Once you have done this, you can pass the `NXTInfo` representing that brick to the `BluetoothNXTManager.createConnection()` method to get a `NXTSocket` allowing you to communicate with the NXT brick, and in turn the Java code running on it:

```java
NXTSocket socket = manager.createConnection(local[0]);
socket.open();
```

(do **not** forget to open the socket after you have it, or you won't be able to send or receive anything.)

Sending commands is as simple as using the `sendCommand` method on an open socket. Receiving commands is event-based, as described in the example for the `Command` class - to add a class implementing `SocketListener` as a listener, do something like this:

```java
socket.addListener(myListener);
```
Where `myListener` is the object to receive the events (which could be `this`). There are two important things to note here:

* If you want your listener to receive the `onConnect` event, you will need to add it as a listener **before** you call the `open()` method.
* The event methods will run on a different thread. Make sure your methods are **thread-safe**, including use of the `synchronized` keyword where necessary.

# For the NXT side

As the NXT-side Bluetooth code only needs to listen for incoming connections rather than initiating a connection, the code is markedly simpler to create for inialization of the socket. A similar system is used on both the NXT and PC: create a `BluetoothManager` class and wait for a connection like so:

```java
BluetoothManager manager = new BluetoothManager();
Socket socket = manager.waitForConnection();
```

And of course, add any relevant listeners (using `this` as an example - might be different in your case):

```java
socket.addListener(this);
socket.open();
```

And you're done. At this point, the `socket` object can be used **exactly** the same as on the PC side, the only difference being that the socket object does not support getting the name and ID of the remote NXT brick, because you're communicating with a PC, not another NXT. The code and theory for adding listeners is exactly the same.

Most of this initialization code is already complete, in the `NXT_BT` class written by Raymond. The `Socket` object should simply be passed to whichever code needs to communicate with the PC - see the comment in the while loop in `NXT_BT.java` for more information.
