# Security Considerations

This document inherits security considerations from the EBML [@!RFC8794, section 16] and Matroska [@!RFC9559, section 26].

When rational numbers defined in (#new-rational-ebml-type) are used,
a denominator with a value of 0 may be unexpectedly found and
processing such a division usually results is some error that needs to be handled.

