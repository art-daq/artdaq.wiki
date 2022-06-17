# *artdaq* Release Notes v3_06_01 (24-Sep-2019)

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

This version of *artdaq* contains several bugfixes and adds experimental
support for s83 and s85.

## Reference

-   Previous version’s [[Release Notes 30600\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_06_01  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_06_01
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_06_01”

### New features:

-   Support \#23121: Add support for art v2_13_00 (s85)

### Bug fixes and Improvements:

-   Bug \#21163: Individual reconfiguration of single BR sometimes
    causes a crash of that BR
-   Bug \#20975: Killing online monitor mid-run causes Dispatcher issues
-   Bug \#21083: RoutingMaster does not retry socket connections or
    report errors
-   Support \#23111: Restarting a crashed EventBuilder doesn’t
    automatically result in data flowing through that EB again
-   Bug \#22706: OM cannot reliably run different (newer) versions of
    art than the DAQ
-   Bug \#22451: DataSenderManager eliminates entry in routing_table\_
    after sending just one fragment
-   Bug \#22429: CommandableFragmentGenerator::ReportCmd should report
    number of generated Fragments
-   Bug \#22398: BoardReaderCore.cc - process_fragments - Sending
    fragment TLOG mod 250

### Operational changes:

-   none

## Dependent Package Notes

-   artdaq_core v3_05_03
-   artdaq_utilities v1_05_01
-   art v3_03_00 (s87), v2_13_00 (s85), v3_02_05 (s83), v3_02_04 (s82),
    v2_11_05 (s73), v2_11_01 (s67)
