# *artdaq* Release Notes v3_07_01 (06-Dec-2019)

## Introduction

This version of artdaq can be built against art v3_02_06 (s92, use
art-v3_02_06c bundle) (<span style="color:red;">experimental</span>),
v3_03_00 (s87), v2_13_00 (s85), v3_02_05 (s83), v3_02_04 (s82) (<span
style="color:yellow;">upon request</span>), v2_11_05 (s73) (<span
style="color:yellow;">upon request</span>) or v2_11_01 (s67) (<span
style="color:yellow;">upon request</span>). It can be built with gcc
v6_4\_0 (e15), gcc v7_3\_0 (e17), gcc v8_2\_0 (s19), clang v7_0\_0 (c7)
or clang v5_0\_1 (c2).

The default set of qualifiers for this version of artdaq is e17:s85.

This version of *artdaq* resolves an issue in [[Release Notes
30700\|v3_07_00]] where the s85-qualified builds of *artdaq* could not
close their root files properly. It is otherwise identical to v3_07_00.

**<span class="color:red">NOTE</span>: This version of artdaq contains a
required configuration change that is not backwards compatible!**

## Reference

-   Previous version’s [[Release Notes 30700\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_07_01  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_07_01
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_07_01”

### New features:

-   None

### Bug fixes and Improvements:

-   Bug \#23719: Prof builds of art fail to close files in v3_07_00

### Operational changes:

-   none

## Dependent Package Notes

-   artdaq_core v3_05_09
-   artdaq_utilities v1_05_03
-   art v3_04_00 (s94), v3_02_06 (s92), v3_03_00 (s87), v2_13_00 (s85),
    v3_02_05 (s83), v3_02_04 (s82), v2_11_05 (s73), v2_11_01 (s67)
