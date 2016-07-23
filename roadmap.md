YAGP - Roadmap

**Stage 1**
* INDI, FAM, REPO, SOUR, OBJE records
* Most common tags / sub-records handled
* Single-threaded
* Simple 'sample' programs 

**Stage 2**
* Multi-threaded
* Add a 'callback' API (consuming app is invoked for each record parsed). May require single-threaded.
* Expanded validation
* HEAD, SUBM, SUBN records
* Memory, performance analysis

**Stage 3**
* GEDCOM validator program
* Storage to database
* Data mining
* Reporting, charts, etc.

**Stage 4?**
* Writing GEDCOM

**Ongoing**
* Heavily unit-tested
* Periodically validate building and running under Mono on Linux
* Exercise with "real world" GED files
* Examine GEDCOM tag statistics for further directions

**Other**
* Improved date parsing
* Rework FTA (Family Tree Analyzer) using YAGP as the GEDCOM parser
* Rework Family.Lines using YAGP
* GEDFANX : build an enhanced GEDFAN generator with "typical" events, NOTE records, partial GEDFAN numbers (e.g. 15.5)
