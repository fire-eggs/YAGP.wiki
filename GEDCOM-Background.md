
# What is GEDCOM?

GEDCOM is the de-facto standard for exchanging genealogical data. All genealogy programs and web services have the means to export GEDCOM files.

## GEDCOM Records

GEDCOM files are a collection of records. The major ones are:

 - INDI: individuals: names; birth, death and other events or attributes
 - FAM: family groups - spouses and children 
 - NOTE: text notes associated to other records
 - SOUR: details regarding fact sources: publications, census, etc.

All these records are accessible via the SharpGedParser library, but without the inter-record connections. The GedWrap library establishes the connections between records, making it easier to determine relationships, or find marriage details for individuals.

## GEDCOM Variants

Almost every genealogy program/service creates their own variation of GEDCOM. The YAGP libraries preserves the data in these variations but will not attempt to interpret it.

*Standards*

The current GEDCOM standard has two versions: 5.5 and 5.5.1. Some programs use a mix of features from either standard. YAGP supports both versions. YAGP will not handle earlier GEDCOM versions.

*Line Endings*

GEDCOM files may be written using Unix (LF), DOS (CR-LF) or Mac (CR) line endings. YAGP does not handle CR line endings.
YAGP will handle "extra" characters such as a LF appearing in a DOS file.

*Character Encoding*

**TBD** ascii/ansel/utf

Many genealogy programs incorrectly identify the character encoding of their GEDCOM files.

**TBD** intl chars should be utf, often are not: may be an issue for cyrillic, etc

*Custom Records and Tags*

Many genealogy programs extend GEDCOM by using custom records or tags. These have a leading underscore. Some of these are "de-facto standard" tags, and YAGP will interpret them. Other custom data is merely stored by YAGP.

*Non-Standard Records*

Other genealogy programs extend GEDCOM by using non-standard records or tags. Non-standard data is stored by YAGP.

## Resources

[GEDCOM Basics](https://www.tamurajones.net/AGentleIntroductionToGEDCOM.xhtml)

[GEDCOM Tags](https://www.tamurajones.net/GEDCOMTags.xhtml)
