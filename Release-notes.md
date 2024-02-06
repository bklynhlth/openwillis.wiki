
### OpenWillis v2.0

**Release date:** Monday February 5th, 2024

Version 2.0 adds support for GPS analysis and addresses potential issues caused by the `min_turn_length` functionality in the speech characteristics function.

If you have feedback or questions, please bring it up in the Dicussions tab

**Contributors**


* [vjbytes102](https://github.com/vjbytes102)
* [anzarabbas](https://github.com/anzarabbas)
* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)

**General updates**

Upgraded requirements, by bumping transformers to ​​version 4.36.0 and downgrading Vosk to version 0.3.44 as to avoid installation issues on MacOS.

**Speech characteristics v2.3**

Updated logic for calculating variables that are affected when a minimum turn length is specified

**GPS analysis v1.0**

A new function for GPS analysis was added; it calculates clinically meaningful measures from passively collected GPS data. Specifically we measure things such as:



* Time and speed of travel
* Time spent idle
* home related variables, such as time spent at home and maximum distance from home during


---

See [release notes for previous versions of OpenWillis](https://github.com/bklynhlth/openwillis/wiki/Release-notes-V1)
