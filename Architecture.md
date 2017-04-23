This is how the planned architecture is shaping up so far:

![](https://github.com/fire-eggs/YAGP/blob/master/Files/Arch_v1.png)

An application needs to use at least one of the Parser or the Forest, otherwise it's not a genealogical application! The WinForms Controls are hopefully useful controls such as Word Cloud, Time Line, charts, reports, etc.

The Parser reads the records from the GEDCOM file and performs "syntactical" verification.

The Forest is a wrapper around the Parser, holding the various "family trees" specified by the GEDCOM file. The Forest provides "higher level" validation / services, not limited to:
- identify "trees" in the GEDCOM file
- establish / verify family relations (INDI to FAM, FAM to INDI)
- verify inter-record references (INDI/FAM to SOUR/NOTE, SOUR to REPO, etc)
- fetch an individual's 'pedigrees' (sets of ancestors)
- perform date parsing / estimation for events

[Diagram made using [Draw.io](https://www.draw.io/) ]