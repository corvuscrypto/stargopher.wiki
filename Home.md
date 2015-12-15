
Welcome to the stargopher wiki! This wiki contains all information about the project. Please look at the sections below for more details!

##Table of Contents
1. [Summary](#summary)
1. [Requirements](#requirements)
1. [Starbound Data](#starbound-data)
 1. [Packet Types](#packet-types)
 1. [Variable Length Quantities](#vlq)
1. [Mod API](#api)

##<a name="summary"></a>Summary

##<a name="requirements"></a>Requirements

##<a name="starbound-data"></a>Starbound Data

###<a name="packet-types"></a>Packet Types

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