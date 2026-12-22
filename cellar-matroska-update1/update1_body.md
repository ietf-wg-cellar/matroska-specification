# Updates to RFC 8794

As this document adds a new EBML type in (#new-rational-ebml-type),
the text in [@!RFC8794, section 11.1.6.9] needs to be updated to include that new type
and allow EBML version 2 to be used.
This specification makes the following update:

- [@!RFC8794, section 11.1.6.9] (add "rational" type)

OLD:

>   The type MUST be set to one of the following values: "integer"
>   (signed integer), "uinteger" (unsigned integer), "float", "string",
>   "date", "utf-8", "master", or "binary".

NEW:

>   The type MUST be set to one of the following values: "integer"
>   (signed integer), "uinteger" (unsigned integer), "float", "string",
>   "date", "utf-8", "master", "binary", or "rational".

- [@!RFC8794, section 11.1.6.6] (allow rational range)

OLD:

>   A numerical range for EBML Elements that are of numerical types
>   (Unsigned Integer, Signed Integer, Float, and Date).  If specified,

NEW:

>   A numerical range for EBML Elements that are of numerical types
>   (Unsigned Integer, Signed Integer, Float, Date, and Rational).  If specified,

- [@!RFC8794, section 11.1.6.6.1] (allow rational range)

OLD:

>   The "range" attribute MUST only be used with EBML Elements that are
>   either signed integer, unsigned integer, float, or date.  The

NEW:

>   The "range" attribute MUST only be used with EBML Elements that are
>   either signed integer, unsigned integer, float, date, or rational.  The

- [@!RFC8794, section 11.2.3] (allow EBML version 2)

OLD:

>   range:    1

NEW:

>   range:    1-2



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


## New Rational EBML Type

This document adds a type to store signed rational numbers to the EBML types listed in [@!RFC8794, section 7].
A rational number consists of a numerator and a denominator.

To define an EBML Rational element using the EBML Schema
the `type` attribute defined in [@!RFC8794, section 11.1.6.9] **MUST** be set to `rational`.

A Rational EBML value is the concatenation of a size octet, an unsigned numerator value and an unsigned denominator value.

The first octet represents the size of the numerator and the sign of the rational value.
The size of the denominator is the size the EBML Element minus the size of the denominator and minus 1.
The sum of numerator size plus the size of the numerator itself **MUST** be less or equal to the size of the EBML Rational Element.

The size of the numerator and denominator **MUST** be between 0 octet included and 8 octets included.
When the size of the numerator is 0, the value of the numerator is 1.
When the size of the denominator is 0, the value of the denominator is 1.
An EBML Rational Element with a zero-octet length represent a rational number of 1.

The length of an EBML Rational Element **MUST** be between 1 octet included and 17 octet included.

The sign of the rational value is coded in the first and most significant bit of the first octet.
If the rational value is negative, the first bit of the numerator size is set to 1.
The size of the numerator is coded in the last four bits of the octet.

The bits of the first octet can be read as in the figure below, with bit 0 the most significant bit:

```
  0               
  0 1 2 3 4 5 6 7 
 +-+-+-+-+-+-+-+-+
 |S| Res | numer |
 |i| erv | ator  |
 |g| ed  |       |
 |n|     | size  |
 +-+-+-+-+-+-+-+-+
```
Figure: EBML Rational First Octet Layout

Bits 1, 2, and 3 are RESERVED.

### Textual expression of rational values

When a rational value is represented textually in an EBML Schema, such as within a `default` or `range` value,
the value **MUST** be expressed as an optional negative sign "-" character,
followed by the numerator integer value, 
followed by the "/" character, 
and ending with the denominator integer value.

An undefined numerator or denominator value in a `range` is expressed with the "x" character.
For example "x/0".

The syntax of a textual rational value is defined using this Augmented Backus-Naur Form (ABNF) [@!RFC5234] notation:

```abnf
textual_rational   = [sign] numerator "/" denominator
sign               = "-"
numerator          = 1*DIGIT / "x"
denominator        = 1*DIGIT / "x"
```


## EBML Version 2

As a EBML Rational Number cannot be parsed by EBML Version "1" readers, version "2" of EBML is added in this document.

When an EBML Rational Element is used, the value of the `EBMLReadVersion` **MUST** be at least "2".

When EBML Rational Elements are used but all of them are optional, i.e., `minOccurs` is not set or set to zero,
it means the EBML stream can be read without these elements.
In that case the `EBMLReadVersion` can be set to "1" or omitted. Otherwise the `EBMLReadVersion` **MUST** be at least "2".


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

