## Update

This update adds checks for US Social Security numbers, UK NHS numbers
and payment cards. These checks allow the upcoming piinata package to
detect and redact these numbers using CRAN dependencies.

As requested in the review of 0.1.0, I removed the single quotes around
ISO/IEC 7064 in DESCRIPTION.

## Check notes

The Windows spelling check flags IEC in ISO/IEC 7064. IEC stands for
International Electrotechnical Commission and is part of the standard's name.

## Reverse dependencies

The CRAN package index lists no reverse dependencies.
