# *artdaq* Release Notes v3_09_03 (30-Nov-2020)

## Introduction

This version of artdaq can be built against art s103, s102, s101, s97,
s96, s94 (<span style="color:orange;">upon request</span>), s92 (<span
style="color:orange;">upon request</span>), s89 (<span
style="color:orange;">upon request</span>), s87, s85, s83 (<span
style="color:orange;">upon request</span>), s82 (<span
style="color:orange;">upon request</span>), s73 (<span
style="color:orange;">upon request</span>) or s67 (<span
style="color:orange;">upon request</span>). It can be built with gcc
v6_4\_0 (e15), gcc v7_3\_0 (e17), gcc v8_2\_0 (s19), gcc v9_3\_0 (s20),
clang v7_0\_0 (c7) or clang v5_0\_1 (c2).

The default set of qualifiers for this version of artdaq is e19:s96.

This version of *artdaq* adds support for the s103 qualifier, and
includes a number of bugfixes discovered during ICARUS/SBND testing.

## Reference

-   Previous version’s [[Release Notes 30902\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_09_03  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_09_03
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_09_03”

### New features:

-   Feature \#25191: Check generated fhicl block names
-   Feature \#25230: Better art process log file locations

### Bug fixes and Improvements:

-   Bug \#25110: TLOG_ARB in
    artdaq/artdaq/ArtModules/ArtdaqInputHelper.hh shouldn’t use low
    hard-coded numbers
-   Bug \#25211: Art crashes in Dispatcher when buffers overwritten

### Operational changes:

-   none

## Dependent Package Notes

-   artdaq_core v3_06_05
-   artdaq_utilities v1_05_09
-   Multiple art versions, qualfiiers documented
    [[cet-is-public:AboutQualifiers\|here]]
