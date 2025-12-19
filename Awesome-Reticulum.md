**A list of Awesome Reticulum adjacent software**

## Non-reference and WIP Reticulum implementations 
- [microReticulum](https://github.com/attermann/microReticulum) - A work in progress C++ implementation targeting MCUs.
- [reticulum-elixir](https://github.com/Sgiath/reticulum) - An Elixir implementation(the last commit was 2 years ago, and it's far from complete).
- [reticulum_ex](https://codeberg.org/int32/reticulum_ex) - Another Elixir implementation, more complete than the one above, but also WIP.
- [reticulum-go](https://git.quad4.io/Networks/Reticulum-Go) - Go implementation.
- [reticulum-packet-rs](https://github.com/Erethon/reticulum-packet-rs) - Library to parse Reticulum packets in Rust.
- [reticulum-rs (Beechat)](https://github.com/BeechatNetworkSystemsLtd/Reticulum-rs) - Different Rust implementation by Beechat
- [reticulum-rs](https://github.com/ellenhp/reticulum-rs) - An abandoned Rust implementation targeting `no_std` usecases.
- [reticulum-zig](https://github.com/ion232/reticulum-zig) - Zig implementation for embedded devices and operating systems.
- [retiuclum-network-stack](https://github.com/sergst83/reticulum-network-stack) - A Java based implementation.
- [rns.js](https://github.com/liamcottle/rns.js/) - An _in-progress_ Javascript implementation of the Reticulum Network Stack
- [rust-reticulum](https://jirijakes.com/code/rust-reticulum/doc/trunk/README.md)- An advanced Rust implementation. [GitHub Mirror](https://github.com/jirijakes/rust-reticulum/tree/master).

## General Resources & Information
- [RMap.world](https://rmap.world/) - Community-provided world map with publicly accessible Reticulum nodes and access points.
- [Reticulum Channel](https://hub.federated.channel/channel/reticulum) - Federated ActivityPub channel providing news and release updates related to Reticulum.

## Interfaces
- [reticulum BLE](https://github.com/torlando-tech/ble-reticulum) - A Bluetooth Low Energy (BLE) interface using BLE mesh (linux only).
- [RNS-over-HTTP](https://git.quad4.io/Reticulum-Interfaces/RNS-over-HTTP) - A Reticulum interface that tunnels traffic over standard HTTP/S POST requests.
- [rns-over-icmp](https://github.com/matvik22000/rns-over-icmp) - Using ICMP PING packets as a transport layer for Reticulum

## Interface Guides
- [Reticulum over DNS (Iodine transport)](https://github.com/markqvist/Reticulum/discussions/1002) - Using Reticulum over DNS using a Iodine tunnel.

## Application-Layer Protocols
- [LXMF](https://github.com/markqvist/LXMF) - Very flexible and extensible messaging protocol with support for voice messages, image messages, file attachments and more.
- [LXST](https://github.com/markqvist/LXST) - Real-time, general purpose voice and signals transport protocol with built-in telephony primitives.

## Tools and software around LXMF and Reticulum
- [RNS-Tools](https://github.com/SebastianObi/RNS-Tools) - Various small programs and tools which use the Reticulum Network Stack
- [LXMF-Tools](https://github.com/SebastianObi/LXMF-Tools) - A collection of programs and tools to work with LXMF.
- [LXMF_messageboard](https://github.com/chengtripp/lxmf_messageboard) - Message board implementation hosted by NomadNet.
- [lxmf-quick-chat](https://github.com/gralexey/lxmf-quick-chat) - Another message board implementation hosted by NomadNet with direct posting.
- [NomadLand](https://github.com/faragher/NomadLand) - A standalone message board implementation.
- [lxmf-message](https://github.com/jooray/lxmf-message) - A Python script to send LXMF messages from the command line.
- [RNS-Tools](https://github.com/SebastianObi/RNS-Tools) - Various tools that use Reticulum as a network stack.
- [POPR](https://github.com/faragher/POPR) - Reticulum LXM distribution based on Post Office Protocol
- [nomadForum](https://codeberg.org/AutumnSpark1226/nomadForum) - Forum/BBS software for NomadNet pages.
- [rns-status-page](https://github.com/Sudo-Ivan/rns-status-page) (Archived) - A status page for the Reticulum Network.
- [rnmon](https://github.com/lbatalha/rnmon) - Monitoring daemon for pushing the status of multiple RNS systems to InfluxDB.
- [rnsh](https://github.com/acehoss/rnsh) - A remote shell utility based on the RNS's `rnx` aiming for a similar experience to SSH.
- [rns-page-node](https://git.quad4.io/RNS-Things/rns-page-node) - A simple way to serve pages and files over the Reticulum network.

## Browsers
- [rBrowser](https://github.com/fr33n0w/rBrowser) - A modern, web-based UI for exploring NomadNet nodes and pages over the Reticulum network.
- [Ren Browser](https://github.com/Sudo-Ivan/Ren-Browser) - NomadNet Page Browser for Desktop and Mobile (Flet).
- [nomadproxy](https://nomadproxy.kujeger.net/) - NomadNet Page proxy to browser pages from your regular browser. 

## Bots
- [lxmf-bot](https://github.com/randogoth/lxmf-bot) - A chatbot Python class for LXMF.
- [LXMFy](https://lxmfy.quad4.io/) - A framework for creating LXMF bots on the Reticulum Network.
- [Awesome LXMFy Bots](https://github.com/lxmfy/awesome-lxmfy-bots) - A list of bots created with LXMFy bot framework.
- [meteobot](https://github.com/fr33n0w/meteobot) - Reticulum LXMF Meteo Bot v1.0 By F.
- [LXMF-WX-Bot](https://github.com/DayleDrinkwater/LXMF-WX-Bot) - A bot to tell you the weather
- [lxmf-echobot](https://github.com/liamcottle/lxmf-echobot) - A simple LXMF echo bot for Reticulum


## Dedicated LXMF Clients
- [NomadNet](https://github.com/markqvist/NomadNet) - Terminal-based client
- [Reticulum MeshChat](https://github.com/liamcottle/reticulum-meshchat) - Desktop GUI client
- [Sideband](https://github.com/markqvist/Sideband) - Cross-platform GUI client
- [Columba](https://github.com/torlando-tech/columba) - Android messaging app using Bluetooth LE over Reticulum
- [lxmf-cli](https://github.com/fr33n0w/lxmf-cli) - Terminal-based Reticulum LXMF messaging client

## Tools & Resources for Creating NomadNet Pages
- [Micron Playground](https://rfnexus.github.io/micron-parser-js/)
- [org-micron](https://codeberg.org/qbit/org-micron) a basic org-backend to convert org-mode files to Micron.
- [NomadNet-Pages](https://github.com/SebastianObi/NomadNet-Pages) - Various small example pages/programs for usage with the NomadNet node server or rns_server_page.

## Alternative installation methods and custom firmware
- Experimental [microReticulum Firmware](https://github.com/attermann/microReticulum_Firmware) for RNode devices with embedded Reticulum Transport Instance
- [SidebandOS iPhone/iPad TestFlight Beta](https://testflight.apple.com/join/ftgW9n0Z) - Open Beta test link for Apple TestFlight
- [Beta RNode_Firmware for iPhone/iPad](https://github.com/cobraPA/RNode_Firmware_iOS/tree/kb_ble_test1) - RNode firmware supporting BLE for iPhone/iPad SidebandOS
- [F-Droid community repo for latest Sideband](https://reticulum.betweentheborders.com/fdroid/repo/) - See [#474](https://github.com/markqvist/Reticulum/discussions/474) for more details
- [F-Droid community repo for older Sideband versions](https://reticulum.betweentheborders.com/fdroid/archive/) - See [#474](https://github.com/markqvist/Reticulum/discussions/474) for more details