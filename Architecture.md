This is how the architecture is shaping up so far.



An application needs to use either the Parser or the Forest, otherwise it's not a genealogical application!

The Parser reads the records from the GEDCOM file and performs "syntactical" verification.

The Forest is a wrapper around the Parser, holding the various "trees" which might be specified by the GEDCOM file. The Forest performs "higher level" validation, not limited to:
- identify "trees" in the GEDCOM file
- verifies inter-record references (INDI to FAM, FAM to INDI, INDI/FAM to SOUR, etc)
- 