# Announce

Headers as typical.

Data:

Field|Size
---|---
Key|64
Name Hash|10
Random Hash|10
Signature|64
Application Data|Varies

Application Data for Peers and Nodes is a string with the friendly name.

Application Data for Propagation Nodes is a msgpacked list.
Field|Type|Use
---|---|---
0|Bool|Enable/disable peer (?)
1|Int|Timestamp
2|Int|Max transfer size, kB