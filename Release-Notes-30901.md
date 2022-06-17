# *artdaq* Release Notes v3_09_00 (24-Jul-2020)

## Introduction

This version of artdaq can be built against art v3_06_02 (s100) (<span
style="color:red;">experimental</span>), v3_05_00 (s96), v3_04_00 (s94),
v3_02_06 (s92, use art-v3_02_06c bundle) (<span
style="color:red;">experimental</span>), v3_03_00 (s87), v2_13_00 (s85),
v3_02_05 (s83), v3_02_04 (s82) (<span style="color:yellow;">upon
request</span>), v2_11_05 (s73) (<span style="color:yellow;">upon
request</span>) or v2_11_01 (s67) (<span style="color:yellow;">upon
request</span>). It can be built with gcc v6_4\_0 (e15), gcc v7_3\_0
(e17), gcc v8_2\_0 (s19), gcc v9_3\_0 (s20), clang v7_0\_0 (c7) or clang
v5_0\_1 (c2).

The default set of qualifiers for this version of artdaq is e17:s85.

This version of *artdaq* adds support for the s100 and e20 qualifiers,
and includes a performance improvement to FragmentBuffer’s Window and
Buffer request modes.

## Reference

-   Previous version’s [[Release Notes 30900\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_09_01  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_09_01
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_09_01”

### New features:

-   Feature \#24744: Add support for art v3_06_02 (s100)

### Bug fixes and Improvements:

-   Bug \#24720: FragmentBuffer’s Buffer Mode is slow to process large
    buffers

### Operational changes:

-   none

## Dependent Package Notes

-   artdaq_core v3_06_01
-   artdaq_utilities v1_05_07
-   art v3_06_02 (s100), v3_05_00 (s96), v3_04_00 (s94), v3_02_06 (s92),
    v3_03_00 (s87), v2_13_00 (s85), v3_02_05 (s83), v3_02_04 (s82),
    v2_11_05 (s73), v2_11_01 (s67)
