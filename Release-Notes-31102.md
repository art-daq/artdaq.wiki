# *artdaq* Release Notes v3_11_02 (16-May-2021)

## Introduction

This version of artdaq can be built against art s116, s114, s112 and
s110. It can be built with gcc v8_2\_0 (e19), gcc v9_3\_0 (e20), or
clang v7_0\_0 (c7).

The default set of qualifiers for this version of artdaq is e20:s110.

This version of *artdaq* fixes the metrics block injection for companion
*art* processes. It also improves several error messages and moves all
“system” TLOG calls to levels \>32.

## Reference

-   Previous version’s [[Release Notes 31101\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_11_02  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_11_02
    <qualifiers> \[debug,prof\]. Example qualifiers: s110-e20)

## *artdaq* version:“v3_11_02”

### New features:

-   \#26778: Add “empty fragment is error” configuration to
    FragmentBuffer

### Bug fixes and Improvements:

-   \#26775: Metrics not sent from art process
-   \#26745: “Active Event \#### is stale” message should include
    timeout

### Operational changes:

-   Added support for s116
-   Updated TLOG levels used in all packages to be in the range 32-63
    (user code should use levels 6-32)

## Dependent Package Notes

-   artdaq_core v3_08_04
-   artdaq_utilities v1_07_02
-   Multiple art versions, qualfiiers documented
    [[cet-is-public:AboutQualifiers\|here]]
