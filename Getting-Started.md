This is **YAGP** - **Y** et **A** nother **G** EDCOM **P** arser. The project consists of two .NET libraries for reading/validating GEDCOM (.ged) files, and a library for writing same. YAGP supports the GEDCOM 5.5 and 5.5.1 versions.

YAGP attempts to be:

 - Fast: parsing is optimized and multithreaded.
 - Careful: data which is non-standard or custom is preserved.
 - Complete: all GEDCOM standard data is parsed.

Hello, GEDCOM
-------------

To quickly get you started, this code shows a simple example using the `GEDWrap` library to read a GEDCOM file: 

    using GEDWrap;
    ...
    string path = <path to GEDCOM file>
    using (Forest f = new Forest())
    {
	    f.LoadGEDCOM(path);
        // Prints the names of everyone in the file
	    foreach (var person in f.AllPeople)
		    Console.Writeline(person.Name);
	}

Forest, Trees, or Twigs
-----------------------

SharpGedParser provides two libraries to access the data from a GEDCOM file.

 1. `SharpGedParser / FileRead` : basic reading of the records from the GEDCOM file. Families, marriages, and children are not connected or validated.
 2. `GEDWrap / Forest`: wraps the basic GEDCOM records. Also verifies and connects family records to spouses and children. Also identifies 'trees' within the file, provides Pedigree data, and determines estimated or range dates.

Use `SharpGedParser` to view simple information like record counts, or basic details about people such as their name or birth date. 

To access marriage data, find 'orphans', or view standardized dates, the `GEDWrap` library is the best route. Pedigrees and adoptions are best found using `GEDWrap`.

Writing
-------

The SharpGedWriter library is available to write GEDCOM files, here is some code: 

    using GEDWrap;
    using SharpGedWriter;
    ...
    string path = <path to GEDCOM file>
    string outpath = <path to write GEDCOM file>
    using (Forest f = new Forest())
    {
        f.LoadGEDCOM(path);

        // write the file
        FileWrite.WriteGED( f.AllRecords, outpath );
    }

