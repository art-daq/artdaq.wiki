# *artdaq* Release Notes v3_10_03 (11-Aug-2021)

## Introduction

This version of artdaq can be built against art s112, s111, s110, s109,
s108, s106, s105. It can be built with gcc v8_2\_0 (s19), gcc v9_3\_0
(s20), or clang v7_0\_0 (c7).

The default set of qualifiers for this version of artdaq is e19:s106.

This version of *artdaq* adds support for *cetmodules* v2-based builds
and the v3_09 *art* series.

## Reference

-   Previous version’s [[Release Notes 30906\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_10_03  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_10_03
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_10_03”

### New features:

-   Feature \#25816: Improve broken_transfer_driver tests

### Bug fixes and Improvements:

-   none

### Operational changes:

-   Updates to CMake and source files to support *cetmodules* v2 and
    *art* v3_09

## Dependent Package Notes

-   artdaq_core v3_07_05
-   artdaq_utilities v1_06_03
-   Multiple art versions, qualfiiers documented
    [[cet-is-public:AboutQualifiers\|here]]
