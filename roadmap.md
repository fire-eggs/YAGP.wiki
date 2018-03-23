YAGP - Roadmap

**Stage 1**
* INDI, FAM, REPO, SOUR, OBJE records
* Most common tags / sub-records handled
* Single-threaded
* Simple 'sample' programs 

**Stage 2**
* Multi-threaded
* Expanded validation
* HEAD, SUBM, SUBN records
* Common non-standard sub-tags (if possible)
* Memory, performance optimization

**Stage 3**
* Writing GEDCOM
* GEDCOM validator program
* Paging to database
* Data mining
* Reporting, charts, etc.

**Stage 4?**
* Add a 'callback' API (consuming app is invoked for each record parsed). May require single-threaded.
* Localization

**Ongoing**
* Heavily unit-tested, including mutation and fuzz testing
* Periodically validate building and running under Mono on Linux
* Exercise with "real world" GED files
* Examine GEDCOM tag statistics for further directions
* Project documentation

**Other**
* Library interface / documentation
* Improved date parsing
* Intelligent birth/death date estimation
* Rework various open source programs using YAGP as the GEDCOM parser
* Rework my Family.Lines project using YAGP
* GEDFANX : build an enhanced GEDFAN generator with "typical" events, NOTE records, partial GEDFAN numbers (e.g. 15.5)
(for information on GEDFAN, see [Tamura Jones GEDFAN](http://www.tamurajones.net/GedFan0.4.0.0.xhtml) )
