These RNode frequency settings are here to provide a starting point when connecting to local Reticulum networks using LoRa. They aren't necessarily "recommended" or official in any way, and it's your responsibility to make sure you aren't breaking any local laws.

See [the manual](https://markqvist.github.io/Reticulum/manual/interfaces.html#interfaces-rnode) for details, and please feel free to add more entries and/or fix those with issues. Settings are `frequency`, `bandwidth`, and `spreadingfactor` in that order.

Note that radios using different `txpower` and `codingrate` values can still communicate ([source](https://github.com/markqvist/Reticulum/discussions/646#discussioncomment-12007561)), so those values are not listed.

> You might also want to check out https://rmap.world for some more regularly updated information.

### Australia
* freq=925875000 | bw=250000 | sf=9 | Western Sydney (sydney.reticulum.au)
* freq=925875000 | bw=250000 | sf=11 | Sydney (VK2DIO T-Beam, [source](https://rmap.world/))
* freq=925875000 | bw=250000 | sf=9 | Brisbane ([source](https://wiki.bmug.com.au/en/Reticulum/Settings))

### Belgium
* freq=867200000 | bw=125000 | sf=8 | Duffel (SiSCD-Node)

### China

* freq=470300000 | bw=125000 | sf=9 | Beijing (BJ-RNS-Node, source)
* freq=471500000 | bw=125000 | sf=10 | Shanghai (SH-LoRa-Gateway)
* freq=472700000 | bw=250000 | sf=8 | Guangzhou (GZ-Reticulum-Hub, source)
* freq=473900000 | bw=125000 | sf=11 | Chengdu (CD-LoRa-Node)

### Finland
* freq=869420000 | bw=125000 | sf=8 | Turku (TurkuFI, [source](https://rmap.world/))

### Germany
* freq=869400000 | bw=250000 | sf=7 | Darmstadt (CCC Darmstadt)
* freq=869525000 | bw=125000 | sf=8 | Wiesbaden (data.haus Germany)

### Italy
* freq=869525000 | bw=250000 | sf=8 | Salerno (F LoRa Node, [source](https://rmap.world/))
* freq=867200000 | bw=125000 | sf=7 | Brescia (N0SIGNAL, [source](https://rmap.world/))
* freq=867200000 | bw=125000 | sf=7 | Treviso (Arg0net RRP, [source](https://rmap.world/))
* freq=433600000 | bw=125000 | sf=12 | Genova (XZ Group LoRa, [source](https://rmap.world/))

### Malaysia / Singapore / Thailand (AS923)
* freq=920500000 | bw=125000 | sf=8 | (LoraWAN Regional Parameters, [source](https://lora-alliance.org/wp-content/uploads/2020/11/lorawan_regional_parameters_v1.0.3reva_0.pdf))

### Netherlands
* freq=867200000 | bw=125000 | sf=8 | Rotterdam Nesselande (Undique)
* freq=869400000 | bw=125000 | sf=8 | Brugge (RNS Brugge Gateway, [source](https://rmap.world/))

### Norway
* freq=869431250 | bw=62500 | sf=7 | ([source](https://rmap.world/))

### Spain
* freq=868200000 | bw=125000 | sf=8 | Madrid (Quixote Radio Shack, [source](https://rmap.world/))

### Sweden
* freq=869525000 | bw=250000 | sf=10 | Gothenburg
* freq=433575000 | bw=125000 | sf=8  | Gothenburg
* freq=869525000 | bw=250000 | sf=10 | Borås
* freq=433575000 | bw=125000 | sf=8  | Borås
* freq=869525000 | bw=250000 | sf=10 | Älvsered
* freq=433575000 | bw=125000 | sf=8  | Älvsered
* freq=866000000 | bw=125000 | sf=8  | Mörbylånga/Bredinge ([source](https://github.com/markqvist/Reticulum/wiki/_compare/f47171c394e5a8d1c15c19be3b6f42c6cb719c14))

### Switzerland
* freq=868000000 | bw=250000 | sf=8 | Bern (Swisslibertarians No, [source](https://rmap.world/))

### United Kingdom
* freq=867500000 | bw=125000 | sf=9 | Various Locations ([source](https://www.youtube.com/watch?v=aBt56UpaQ0E))
* freq=867500000 | bw=125000 | sf=9 | St. Helens (Reginald Rd LoRa, [source](https://rmap.world/))
* freq=867500000 | bw=125000 | sf=9 | Edinburgh (VonChaos 868MHz, [source](https://rmap.world/))
* freq=2427000000 | bw=812500 | sf=7 | Edinburgh (VonChaos 2.4GHz, [source](https://rmap.world/))

### United States
* freq=914875000 | bw=125000 | sf=8 | Portsmouth NH (Kaizen)
* freq=914875000 | bw=125000 | sf=8 | Olympia WA (Solar RNode 344F, [source](https://rmap.world/))
* freq=914875000 | bw=125000 | sf=8 | Chicago IL (chicago_nomad, [source](https://rmap.world/))