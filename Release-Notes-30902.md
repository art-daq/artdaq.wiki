# *artdaq* Release Notes v3_09_02 (23-Oct-2020)

## Introduction

This version of artdaq can be built against art s102, s101 (<span
style="color:red;">experimental</span>), s97, s96, s94 (<span
style="color:yellow;">upon request</span>), s92 (<span
style="color:yellow;">upon request</span>), s89 (<span
style="color:yellow;">upon request</span>), s87, s85, s83 (<span
style="color:yellow;">upon request</span>), s82 (<span
style="color:yellow;">upon request</span>), s73 (<span
style="color:yellow;">upon request</span>) or s67 (<span
style="color:yellow;">upon request</span>). It can be built with gcc
v6_4\_0 (e15), gcc v7_3\_0 (e17), gcc v8_2\_0 (s19), gcc v9_3\_0 (s20),
clang v7_0\_0 (c7) or clang v5_0\_1 (c2).

The default set of qualifiers for this version of artdaq is e19:s96.

This version of *artdaq* adds support for the s102 and s97 qualifiers,
and includes a number of bugfixes discovered during ICARUS/SBND testing.

## Reference

-   Previous version’s [[Release Notes 30901\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_09_02  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_09_02
    <qualifiers> \[debug,prof\]

## *artdaq* version:“v3_09_02”

### New features:

-   none

### Bug fixes and Improvements:

-   Bug \#24242: Dispatcher responds “busy” in subrun_example
-   Bug \#24970: DataSenderManager in BoardReader is constructed after
    data flow has already started
-   Bug \#25007: Services which try to open Input file fail when
    artdaq-based Input is used
-   Bug \#25056: Fragment Buffer defaults to uint32_t(–1) for Stale
    Fragment timeout
-   Bug \#25085: EventDump only prints one RawEventHeader per event

### Operational changes:

-   Feature \#25081: minor adjustment TRACE/TLOG lvls for new trace
    version with added non-debug levels

## Dependent Package Notes

-   artdaq_core v3_06_03
-   artdaq_utilities v1_05_08
-   Multiple art versions, qualfiiers documented
    [[cet-is-public:AboutQualifiers\|here]]
