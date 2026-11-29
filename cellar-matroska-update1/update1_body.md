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

`added` is a non-negative integer expressing the date when a given element was added to the EBML Schema of an EBML `DocType`.
The value is in the form "YYYYMMDD" where YYYY represents the year similar to the `date-fullyear` in [@!RFC3339, section 5.6],
"MM" represents the month similar to the `date-month` in [@!RFC3339, section 5.6],
and "DD" represents the month similar to the `date-mday` in [@!RFC3339, section 5.6].

The "-" separator is not included for easier comparison in XSLT.

The syntax of the `added` values is defined using this ABNF [@!RFC5234]:

```abnf
date-fullyear   = 4DIGIT
date-month      = 2DIGIT  ; 01-12
date-mday       = 2DIGIT  ; 01-28, 01-29, 01-30, 01-31 based on
                          ; month/year

added           = date-fullyear date-month date-mday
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

# New Elements

