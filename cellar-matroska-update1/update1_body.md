# EBML Schema Additions

This document adds attributes to the EBML Schema defined in [@!RFC8794, section 11.1].
These attributes allow tracking if and when EBML elements and enum values
were added to an EBML Schema without changing the EBML `DocType` version.

## New `<EBMLSchema>` Attributes

### update Attribute

A new attribute is added to the list of `<EBMLSchema>` attributes found in [@?RFC8794, section 11.1.4].

Within an EBML Schema, the XPath of the new `@update` attribute is `/EBMLSchema/@update`.

`update` is a non-negative and non-zero integer expressing the update version in which a given element was added to the EBML Schema of an EBML `DocType`.

The syntax of the `update` values is defined using this Augmented Backus-Naur Form (ABNF) [@!RFC5234] notation:

```abnf
update           = 1*DIGIT
```

The `update` attribute is **OPTIONAL** within the `<EBMLSchema>` Element and the EBML Element text definition.
If the `update` attribute is not present the element is considered to have always
been present in `minver` [@!RFC8794, section 11.1.6.13] version of the format it's defined for.

### added Attribute

A new attribute is added to the list of `<EBMLSchema>` attributes found in [@?RFC8794, section 11.1.4].

Within an EBML Schema, the XPath of the new `@added` attribute is `/EBMLSchema/@added`.

`added` is the date when a given element was added to the EBML Schema of an EBML `DocType`.
The value is in the form "YYYY-MM-DD" where YYYY represents the year,
"MM" represents the month, and "DD" represents the day.
The value is similar to the `full-date` of the ABNF definition in [@!RFC3339, section 5.6].

The syntax of the `added` values is defined using this ABNF [@!RFC5234]:

```abnf
date-fullyear   = 4DIGIT
date-month      = 2DIGIT  ; 01-12
date-mday       = 2DIGIT  ; 01-28, 01-29, 01-30, 01-31 based on
                          ; month/year
full-date       = date-fullyear "-" date-month "-" date-mday

added           = full-date
```

The `added` attribute is **OPTIONAL** within the `<EBMLSchema>` Element and the EBML Element text definition.
If the `added` attribute is not present the element is considered to have always
been present in `minver` [@!RFC8794, section 11.1.6.13] version of the format it's defined for.

## New `<enum>` Attributes

### update Attribute

A new attribute is added to the list of `<enum>` attributes found in [@?RFC8794, section 11.1.13].

Within an EBML Schema, the XPath of the new `@update` attribute is `/EBMLSchema/element/restriction/enum/@update`.

The value of the `update` attribute is a non-negative and non-zero integer
expressing the update version in which a given enum value was added to the EBML Schema of an EBML `DocType`.
The format of the value is the same as the `added` attribute in (#update-attribute).

The `update` attribute is **OPTIONAL** within the `<enum>` Element and the enum text definition.
If the `update` attribute is not present the enum value is considered to have always
been present in `minver` [@!RFC8794, section 11.1.6.13] version of the enum it's defined for.

### added Attribute

A new attribute is added to the list of `<enum>` attributes found in [@?RFC8794, section 11.1.13].

Within an EBML Schema, the XPath of the new `@added` attribute is `/EBMLSchema/element/restriction/enum/@added`.

The value of the `added` attribute is a non-negative integer expressing the date when a given enum value was added to the EBML Schema of an EBML `DocType`.
The format of the value is the same as the `added` attribute in (#added-attribute).

The `added` attribute is **OPTIONAL** within the `<enum>` Element and the enum text definition.
If the `added` attribute is not present the enum value is considered to have always
been present in `minver` [@!RFC8794, section 11.1.6.13] version of the enum it's defined for.

# EBML Schema Values

All the new elements added in (#new-elements) have a `minver` attribute of "4" and an `update` attribute of "1".
If they are present in a Matroska file the EBML Header **MUST** have a `DocTypeVersion` of "4" or more, see [@!RFC8794, section 11.2.7]

# Zstandard Compression

This document adds value "4" to the `ContentCompAlgo` element ([@RFC9559, section 5.1.4.1.31.6]).
It corresponds to the Zstandard (zstd) compression algorithm [@!RFC8878].

A compressed chunk of data in Matroska, based on the `ContentEncodingScope` ([@RFC9559, section 5.1.4.1.31.3]),
consists of a Zstandard Frame, as defined in [@!RFC8878, section 3.1.1] without the 4 bytes `Magic_Number` 0xFD2FB528.

When the Zstandard compression algorithm is used, the `ContentCompSettings` element ([@RFC9559, section 5.1.4.1.31.7])
**MAY** optionally contain a dictionary to improve compression efficiency.
The dictionary Format correspond to the Dictionary Format described in [@!RFC8878, section 5] without the 4 bytes `Magic_Number` 0xEC30A437.

# New Elements

