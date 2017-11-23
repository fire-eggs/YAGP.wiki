This is **YAGP** - **Y** et **A** nother **G** EDCOM **P** arser. The project consists of two .NET libraries for reading/validating GEDCOM (.ged) files. YAGP supports the GEDCOM 5.5 and 5.5.1 versions.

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
 2. `GEDWrap / Forest`: wraps the basic GEDCOM records, validating and connecting family records to spouses and children. `GEDWrap` also identifies 'trees' within the file, calculates estimated/range dates, and provides Pedigree fuctions.

Use `SharpGedParser` if you want to view simple information like record counts, or basic details about relatives such as name, and the entered birth or death date.

When accessing information such as marriage details, parental or child relationships, 'orphans', and standardized dates, the `GEDWrap` library provides many capabilities.
