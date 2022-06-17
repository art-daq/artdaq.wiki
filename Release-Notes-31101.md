# *artdaq* Release Notes v3_11_01 (15-Feb-2021)

## Introduction

This version of artdaq can be built against art s114, s112 and s110. It
can be built with gcc v8_2\_0 (e19), gcc v9_3\_0 (e20), or clang v7_0\_0
(c7).

The default set of qualifiers for this version of artdaq is e20:s110.

This version of *artdaq* adds a handle to the FragmentBuffer for use in
FragmentGenerators. This functionality was used in the *emphatic*
test-beam experiment.

## Reference

-   Previous version’s [[Release Notes 31100\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq/v3_11_01  
    (or use pullProducts ${product_dir} slf7 artdaq-v3_11_01
    <qualifiers> \[debug,prof\]. Example qualifiers: s110-e20)

## *artdaq* version:“v3_11_01”

### New features:

-   Add GetFragmentBuffer() method to CommandableFragmentGenerator

### Bug fixes and Improvements:

-   none

### Operational changes:

-   Added support for s114, which involved changing from
    hep_concurrency::RecursiveMutex to std::recursive_mutex in
    RootDAQOutFile

## Dependent Package Notes

-   artdaq_core v3_08_01
-   artdaq_utilities v1_07_01
-   Multiple art versions, qualfiiers documented
    [[cet-is-public:AboutQualifiers\|here]]
