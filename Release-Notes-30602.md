# *artdaq* Release Notes v3_06_02 (09-Oct-2019)

## Introduction

This version of artdaq can be built against art v3_03_00 (s87), v2_13_00
(s85) (<span style="color:red;">experimental</span>), v3_02_05 (s83)
(<span style="color:red;">experimental</span>), v3_02_04 (s82), v2_11_05
(s73) or v2_11_01 (s67). It can be built with gcc v6_4\_0 (e15), gcc
v7_3\_0 (e17), gcc v8_2\_0 (s19), clang v7_0\_0 (c7) or clang v5_0\_1
(c2). Supported combinations are s67-e15, s67-e17, s67-c2, s73-e17,
s73-c2, s82-e17, s82-e19, s82-c2, s82-c7, s83-e17, s83-e19, s83-c2,
s83-c7, s85-e17, s85-c2, s87-e17, s87-e19, s87-c2, s87-c7.

The default set of qualifiers for this version of artdaq is e15:s67.

This version of *artdaq* resolves a critical issue which prevented log
messages from reaching MessageFacility.

## Reference

-   Previous version’s [[Release Notes 30601\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_06_02  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_06_02
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_06_02”

### New features:

-   Feature \#22372: daqinterface - can it check, before start, for
    stale sharedmemory segments for the appropriate partition?
    (Implementation of partition-specific shared memory keys)
-   Feature \#23328: EventDump verbose mode unnecessary copies

### Bug fixes and Improvements:

-   Bug \#23363: Missing messages in MessageFacilityViewer

### Operational changes:

-   none

## Dependent Package Notes

-   artdaq_core v3_05_07
-   artdaq_utilities v1_05_02
-   art v3_03_00 (s87), v2_13_00 (s85), v3_02_05 (s83), v3_02_04 (s82),
    v2_11_05 (s73), v2_11_01 (s67)
