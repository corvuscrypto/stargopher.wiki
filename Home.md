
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
0 | Protocol Version | 29 | Update Tile Protection
1 | Server Disconnect | 30 | Modify Tile List
2 | Connect Success | 31 | Damage Tile Group
3 | Connect Failure | 32 | Collect Liquid
4 | Handshake Challenge | 33 | Request Drop
5 | Chat Received | 34 | Spawn Entity
6 | Time Update | 35 | Entity Interact
7 | Celestial Response | 36 | Connect Wire
8 | Player Warp Result | 37 | Disconnect All Wires
9 | Client Connect | 38 | Open Container
10 | Client Disconnect Request | 39 | Close Container
11 | Handshake Response | 40 | Container Swap
12 | Player Warp | 41 | Item Apply In Container
13 | Fly Ship | 42 | Container Start Crafting
14 | Chat Sent | 43 | Container Stop Crafting
15 | Celestial Request | 44 | Burn Container
16 | Client Context Update | 45 | Clear Container
17 | World Start | 46 | World Client StateUpdate
18 | World Stop | 47 | Entity Create
19 | Central Structure Update | 48 | Entity Update
20 | Tile Array Update | 49 | Entity Destroy
21 | Tile Update | 50 | Hit Request
22 | Tile Liquid Update | 51 | Damage Request
23 | Tile Damage Update | 52 | Damage Notification
24 | Tile Modification Failure | 53 | Entity Message
25 | Give Item | 54 | EntityMessageResponse
26 | Container SwapResult | 55 | Update World Properties
27 | Environment Update | 56 | Heartbeat Update
28 | Entity Interact Result



###<a name="vlq"></a>Variable Length Quantities
Starbound uses a unique mix of its own VLQ variant as well as the regular VLQ type used in most communication systems (see [https://en.wikipedia.org/wiki/Variable-length_quantity](https://en.wikipedia.org/wiki/Variable-length_quantity)). A negative VLQ indicates the use of compression (zlib). 

The Starbound VLQ decoding algorithm:
```C++
int readSVLQ(char data[]) {
 int result;
 int i;
 while (++i) {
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