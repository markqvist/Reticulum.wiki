# Announce

Headers as typical.

Data:

Field|Size|Content
---|---|---
Public Key|32| Identity's public encryption key
Signing Key|32| Identity's public signing key
Name Hash|10 | Full hash of expanded name
Random Hash|10| Random Hash [5 bytes] + time[5 bytes]
Ratchet|32| Ed25519 Ratchet Hash
Signature|64| Ed25519 signature of signed data
Application Data|Varies: 0 - 285| String or msgpack data

Legacy Application Data for Peers and Nodes is a string with the friendly name. Modern Announces use a msgpacked array that contains the name as an array of bytes and the ticket cost, if any.

Field|Type|Use
---|---|---
0|Array|Friendly name
1|Byte|Ticket value


Application Data for Propagation Nodes is a msgpacked list.


Field|Type|Use
---|---|---
0|Bool|Enable/disable peer (?)
1|Int32|Timestamp
2|Int16|Max transfer size, kB

Maximum specified Application Data length on wire is 465 bytes. With a type 1 header, absolute maximum is 481 bytes before violating MDU. An announce, using a type 2 header and with 148 bytes of fixed data, limits the Application Data in an announce to 317 bytes; it is good practice to keep this data as small as possible due to transmission to all stations, including LoRa and RF equipped nodes. Given the limited memory on MCUs, this may be application limited.

Signed data consists of the destination hash, public keys, name hash, random hash, and (if applicable) app_data.