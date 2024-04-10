# Announce

Headers as typical.

Data:

Field|Size|Content
---|---|---
Key|64| Identity's public key
Name Hash|10 | Full hash of expanded name
Random Hash|10| Random Hash [5 bytes] + time[5 bytes]
Signature|64| Ed25519 signature of signed data
Application Data|Varies| String or msgpack data

Application Data for Peers and Nodes is a string with the friendly name.

Application Data for Propagation Nodes is a msgpacked list.

Maximum specified Application data length is 465 bytes. With a type 1 header, absolute maximum is 481 bytes before violating MDU. 

Field|Type|Use
---|---|---
0|Bool|Enable/disable peer (?)
1|Int|Timestamp
2|Int|Max transfer size, kB



Signed data consists of the destination hash, public key, name hash, random hash, and (if applicable) app_data.