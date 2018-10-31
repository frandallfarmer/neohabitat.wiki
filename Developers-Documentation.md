# API Documents for NeoHabitat

* ### Get, Run and Develop NeoHabitat
  * Play <i>Neo</i>Habitat: [Getting Started](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/getting_started.md)
    * UI [Quick Reference](https://github.com/frandallfarmer/neohabitat/wiki/Habitat-Quick-Reference)
    * [Habitat Manual](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Habitat_Manual_1988.pdf)
    * [Club Caribe Guidebook](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Club_Caribe_Guidebook.pdf) 
  * Most contributors are expected to fork the repo, build, and run your own server...
    * [frandallfarmer/neohabitat](https://github.com/frandallfarmer/neohabitat) Project repository: Fork This! 
    * [Developer Installation/Build Instructions](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/getting_started.md) - current supports: Docker, Vagrant and Eclipse
    * Join the [NeoHabitat Slack](http://slack.neohabitat.org) We make up the documentation gap.

* ### The Work
 * [The Lessons of Lucasfilm's Habitat](http://www.fudco.com/chip/lessons.html) Primer on the project. Read this.
 * [Issues](https://github.com/frandallfarmer/neohabitat/issues) If you want to work on priority items, take one of these.
 * [Habitat Object Types/Classes - Current Status](Habitat-Types-aka-NeoHabitat-Classes)
 * [How to port a PL1 Habitat Type to a NeoHabitat "Elko Mod" Java Class](Notes-translating-Habitat-Object-Types)

* ### Platform and Toolchain Documentation
 * [API Root <small> (javadoc)</small>](https://frandallfarmer.github.io/neohabitat-doc/docs/apidocs/index.html) includes all java components.
  * [org.made.neohabitat](https://frandallfarmer.github.io/neohabitat-doc/docs/apidocs/org/made/neohabitat/package-summary.html) interfaces &amp; superclasses for the Neohabitat mod-objects
  * [org.made.neohabitat.mods](https://frandallfarmer.github.io/neohabitat-doc/docs/apidocs/org/made/neohabitat/mods/package-summary.html) Neohabitat Class-Mods for regions, avatars, and all the rest
 * [bridge/Habitat2ElkoBridge.js<small> (jsdoc)</small>](https://frandallfarmer.github.io/neohabitat-doc/docs/bridge/symbols/_global_.html) c64 client <-> server service: spans 30yrs
 * [test/Telko.js<small> (jsdoc)</small>](https://frandallfarmer.github.io/neohabitat-doc/docs/test/symbols/_global_.html)  Telko.js testing tool - Paste JSON w/smart keyword substitution.
 * [beta.list](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/beta.list) [new.list](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/new.list), the resource lists of all the classes and the offsets to their resources. aka the `style` list. See [Object_data](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Object_data) should help with `gr_state` data per image, check and habitat source archive for more. We are uncertain which of [beta|new].list is accurate for the available database.
 * [How to set Patterns/Colors](https://github.com/frandallfarmer/neohabitat/wiki/Notes-on-Setting-Habitat-Patterns-and-Colors)

* ### Supporting Platform and Tools
 * [Q-Link Reloaded, NeoHabitat fork](https://github.com/frandallfarmer/qlink) handles legacy xmit protocol and QLink front door/registration
 * [Manual/Docs for Elko](http://fudco.github.io/Elko/), the open source platform underpinning the Neoclassical Habitat Server Project
 * [VICEjs](https://github.com/Sgeo/vice32.js) - An Emscripten port of the Commodore 64 emulator VICE, version 3.2 by [Sgeo](https://github.com/Sgeo) which we use for our browser client


* ### 1988 Lucasfilm/Fujitsu Tech Transfer Documentation
 * [Habitat Tech Transfer (pdf)](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Habitat_Tech_Transfer_FULL.pdf)

<a href="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/The_Contents_Vector_(Corrected).png"><img src="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/The_Contents_Vector_(Corrected).png" alt="The Contents Vector" width=150px/></a>
<a href="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Habitat-C64_Color_Map.png"><img src="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Habitat-C64_Color_Map.png" alt="Habitat/C64 Color Map" width=150px/></a>
<a href="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Habitat_Region_Design_Worksheet.png"><img src="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Habitat_Region_Design_Worksheet.png" alt="Habitat Region Design Worksheet" width=150px/></a>
<a href="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/The_Habitat_Message_Packet.png"><img src="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/The_Habitat_Message_Packet.png" alt="The Habitat Message Packet" width=150px/></a>
<a href="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Habitat_Standard_Patterns.png"><img src="https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/historical/Habitat_Standard_Patterns.png" alt="Habitat Standard Patterns" width=150px/></a>