
Welcome to the stargopher wiki! This wiki contains all information about the project. Please look at the sections below for more details!

##Table of Contents
1. [Summary](#summary)
1. [Requirements](#requirements)
1. [Starbound Data](#starbound-data)
 1. [Packet Types](#packet-types)
 1. [Variable Length Quantities](#vlq)
1. [Mod API](#api)

##<a name="summary"></a>Summary
This project is an effort to make a developer-moddable server for Starbound so that as much custom extensibility is incorporated with as little complication as possible. Currently the mod server allows for adding in scheduled routines, like broadcasting a message of the day, and also allows the implementation of a command interface for custom chat commands.
 
It is my hope that some day this could be used more widespread. I have chosen Golang as the primary language due to its handling of connections and concurrent threads as well as its portability when compiling programs on Windows, Mac, and Linux. I hope others share my sentiment that while languages like Python and Ruby offer easy plugin capability and languages like C++ and C offer great power and lightning fast TCP handling, Golang lies within a happy middleground. While plugins aren't possible with a language like Golang, I still am curious as to how it ultimately will be able to handle such a use case as a moddable server.
##<a name="requirements"></a>Requirements
Requirements for running a Stargopher server are a Windows, Mac, or Linux machine (preferably with 64 bit computing) that has golang installed. Currently you must implement the initialization of stargopher into your own Go scripts. However, when the API is posted, you'll see that this is trivial :). 

You of course must have Starbound as well!
##<a name="starbound-data"></a>Starbound Data

Currently I am compiling as much information as possible about the data sent with each packet type. I am already making a lot of progress with things like the client connect packet, but I am still far off from understanding the data in each packet. The Starbound devs seem like they aren't going to be letting any of this information be public, but that's okay. With help from the community, we can reverse engineer the data eventually :)

###<a name="packet-types"></a>Packet Types

This is a compiled list of the packet types. This is the culmination of the work from the folks at starryPy, not me. Credit where due!

Packet ID | Packet Type | Packet ID | Packet Type
:-------: | ----------- | :-------: | -----------
0 | Protocol Version | 29 | UpdateTileProtection
1 | ServerDisconnect | 30 | ModifyTileList
2 | ConnectSuccess | 31 | DamageTileGroup
3 | ConnectFailure | 32 | CollectLiquid
4 | HandshakeChallenge | 33 | RequestDrop
5 | ChatReceived | 34 | SpawnEntity
6 | TimeUpdate | 35 | EntityInteract
7 | CelestialResponse | 36 | ConnectWire
8 | PlayerWarpResult | 37 | DisconnectAllWires
9 | ClientConnect | 38 | OpenContainer
10 | ClientDisconnectRequest | 39 | CloseContainer
11 | HandshakeResponse | 40 | ContainerSwap
12 | PlayerWarp | 41 | ItemApplyInContainer
13 | FlyShip | 42 | ContainerStartCrafting
14 | ChatSent | 43 | ContainerStopCrafting
15 | CelestialRequest | 44 | BurnContainer
16 | ClientContextUpdate | 45 | ClearContainer
17 | WorldStart | 46 | WorldClientStateUpdate
18 | WorldStop | 47 | EntityCreate
19 | CentralStructureUpdate | 48 | EntityUpdate
20 | TileArrayUpdate | 49 | EntityDestroy
21 | TileUpdate | 50 | HitRequest
22 | TileLiquidUpdate | 51 | DamageRequest
23 | TileDamageUpdate | 52 | DamageNotification
24 | TileModificationFailure | 53 | EntityMessage
25 | GiveItem | 54 | EntityMessageResponse
26 | ContainerSwapResult | 55 | UpdateWorldProperties
27 | EnvironmentUpdate | 56 | HeartbeatUpdate
28 | EntityInteractResult



###<a name="vlq"></a>Variable Length Quantities
Starbound uses a unique mix of its own VLQ variant as well as the regular VLQ type used in most communication systems (see [https://en.wikipedia.org/wiki/Variable-length_quantity](https://en.wikipedia.org/wiki/Variable-length_quantity)). A negative VLQ indicates the use of compression (zlib). 

The Starbound VLQ decoding algorithm:
```C++
int readSVLQ(char data[]) {
 int result;
 int i;
 while (i++) {
  result = (value << 7) | (data[i] & 0x7f);
  if ( (data[i] & 0x80) == 0 ) {
   break;
  }
 }
 if ( (value & 1) == 0 ) {
  return result >> 1;
 }
 return -((result >> 1) + 1);
}
```

The Starbound VLQ type is so far only found to be used at the beginning of the packet (starting at the second byte in big-endian). For other VLQs, the normal decoding algorithm is used.
##<a name="api"></a>API
While there is an API available, currently it is not finalized. When I get around to it I will post some of the API here. However, it is suggested that you experiment with the code at this point and see if there are better ways to do things :)