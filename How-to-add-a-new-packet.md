First thing, is FOLLOW the way the packages work


Main packets package: [ca.soccer1992.lavaproxy.packets](https://github.com/soccer1992/LavaProxy/tree/master/src/main/java/ca/soccer1992/lavaproxy/packets)

if a packet goes from server -> CLIENT, use CLIENT package
otherwise if it goes from the client to the SERVER, use SERVER package

Now, heres how make your packet:
We'd recommend copy pasting a packet already made as a starting point.
Look at the packet on the [Minecraft Wiki](https://minecraft.wiki/w/Java_Edition_protocol/Packets#) to find the Packet ID, and arguments.
Reimplement that in the packet class you copied.

Next part: Making the packet be handled

Open the PacketHandler for the state you would send/get the packet in (e.g LoginHandler if it gets sent/recieved in the LOGIN state)

Implement the packet



Make sure to put a else if:
e.g else if (p instanceof final ExamplePacket packet) {

And then you can interact with the [Connection](https://github.com/soccer1992/LavaProxy/blob/master/src/main/java/ca/soccer1992/lavaproxy/Connection.java) class to interact with the connection.

Next part: Registering the packet

Like the packethandler, open the STATEReader (STATE = Packet STATE, e.g [LoginHandler](https://github.com/soccer1992/LavaProxy/blob/master/src/main/java/ca/soccer1992/lavaproxy/packets/readers/LoginReader.java))

You should see something like this:
```java
    public Map<Class<? extends Packet>, List<DefinitionPair>> serverDefinitions = Map.of(
            LoginStart.class, List.of(
                    new DefinitionPair(MinecraftVersions.MINECRAFT_1_8, 0x00)
            )
    );
    public Map<Class<? extends Packet>, List<DefinitionPair>> clientDefinitions = Map.of(
            LoginKick.class, List.of(
                    new DefinitionPair(MinecraftVersions.MINECRAFT_1_8, 0x00)
            ),
            CompressionPacket.class, List.of(
                    new DefinitionPair(MinecraftVersions.MINECRAFT_1_8, 0x03)
            )
    );

```
Add your packet to the definitions (its very easy to learn the format)
And just make a pull request, YOUR DONE!!