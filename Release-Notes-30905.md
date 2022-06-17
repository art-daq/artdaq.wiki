# *artdaq* Release Notes v3_09_05 (01-Mar-2021)

## Introduction

This version of artdaq can be built against art s106, s105, s104, s103,
s97. It can be built with gcc v8_2\_0 (s19), gcc v9_3\_0 (s20), or clang
v7_0\_0 (c7).

The default set of qualifiers for this version of artdaq is e19:s97.

This version of *artdaq* adds support for the s105 and s106 qualifiers,
and includes a fix to TransferInput message rates as well as thread
naming.

## Reference

-   Previous version’s [[Release Notes 30904\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_09_05  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_09_05
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_09_05”

### New features:

-   Feature \#25405: Add names to threads to help debug performance
    issues
-   Feature \#25540: Add s105 and s106, remove old versions and
    compatiblity code

### Bug fixes and Improvements:

-   Bug \#25441: TransferWrapper Warning message spam
-   Bug \#25538: Timeout parameters are not passed from DAQInterface to
    artdaq applications

### Operational changes:

-   none

## Dependent Package Notes

-   artdaq_core v3_06_10
-   artdaq_utilities v1_05_11
-   Multiple art versions, qualfiiers documented
    [[cet-is-public:AboutQualifiers\|here]]
