# *artdaq* Release Notes v3_09_04 (08-Jan-2021)

## Introduction

This version of artdaq can be built against art s104, s103, s102, s101,
s97, s96, s94 (<span style="color:orange;">upon request</span>), s92
(<span style="color:orange;">upon request</span>), s89 (<span
style="color:orange;">upon request</span>), s87, s85, s83 (<span
style="color:orange;">upon request</span>), s82 (<span
style="color:orange;">upon request</span>), s73 (<span
style="color:orange;">upon request</span>) or s67 (<span
style="color:orange;">upon request</span>). It can be built with gcc
v6_4\_0 (e15), gcc v7_3\_0 (e17), gcc v8_2\_0 (s19), gcc v9_3\_0 (s20),
clang v7_0\_0 (c7) or clang v5_0\_1 (c2).

The default set of qualifiers for this version of artdaq is e19:s96.

This version of *artdaq* adds support for the s104 qualifier, and
includes a number of bugfixes discovered during ICARUS/SBND testing.

## Reference

-   Previous version’s [[Release Notes 30903\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_09_04  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_09_04
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_09_04”

### New features:

-   Feature \#22188: Calculate code coverage of artdaq unit tests

### Bug fixes and Improvements:

-   Bug \#25281: RequestBuffer segfaults in Mu2e
-   Bug \#25328: SIGABRT in FragmentBuffer

### Operational changes:

-   none

## Dependent Package Notes

-   artdaq_core v3_06_08
-   artdaq_utilities v1_05_10
-   Multiple art versions, qualfiiers documented
    [[cet-is-public:AboutQualifiers\|here]]
