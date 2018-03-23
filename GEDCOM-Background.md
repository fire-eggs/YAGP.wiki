
# What is GEDCOM?

GEDCOM is the de-facto standard for exchanging genealogical data. All genealogy programs and web services have the means to export GEDCOM files.

## GEDCOM Records

GEDCOM files are a collection of records. The major ones are:

 - INDI: individuals: names; birth, death and other events or attributes
 - FAM: family groups - spouses and children 
 - NOTE: text notes associated to other records
 - SOUR: details about fact sources: publications, census, etc.

The SharpGedParser library provides all records, but inter-record connections are not established. The GedWrap library will find all inter-record connections. Using connections, it is easier to find relationships, or find marriage details for people.

## GEDCOM Variants

Almost every genealogy program/service creates their own variation of GEDCOM. YAGP does not interpret non-standard GEDCOM, but will store it unchanged.

*Standards*

The current GEDCOM standard has two versions: 5.5 and 5.5.1. Some programs use a mix of features from either standard. YAGP supports both versions. YAGP will not handle earlier GEDCOM versions.

*Line Endings*

GEDCOM files exist using Unix (LF), DOS (CR-LR), or Mac (CR) line endings. YAGP does not handle CR line endings.
YAGP will handle "extra" characters such as a LF appearing in a DOS file.

*Character Encoding*

**TBD** ascii/ansel/utf

Many genealogy programs use an incorrect character encoding in their GEDCOM files.

**TBD** intl chars should be utf, often are not: may be an issue for cyrillic, etc

*Custom Records and Tags*

Many genealogy programs extend GEDCOM by using custom records or tags. These have a leading underscore. Some of these are "de-facto standard" tags, and YAGP will interpret them. YAGP stores other custom data unchanged.

*Non-Standard Records*

Other genealogy programs extend GEDCOM by using non-standard records or tags. Non-standard data is stored by YAGP.

## Resources

[GEDCOM Basics](https://www.tamurajones.net/AGentleIntroductionToGEDCOM.xhtml)

[GEDCOM Tags](https://www.tamurajones.net/GEDCOMTags.xhtml)
