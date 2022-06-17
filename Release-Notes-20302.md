# *artdaq* Release Notes 2.03.02 (16-Aug-2017)

## Introduction

This version of *artdaq* resolves some issues with s50 that were
encountered with *artdaq* v2_03_01.

This version of *artdaq* can be built against *art* v2_07_03 (s50),
v2_06_03 (s48), v2_06_02 (s47), or v2_06_01 (s46). It can be built with
*gcc* v4_9\_3a (e10) and *gcc* v6_3\_0 (e14).

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is *e10:s46*,
which implies the *eth* qualifier.

## Reference

-   Previous version’s [[Release Notes 2.03.01\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v2_03_02
    (or use pullProducts ${product_dir} \[slf6,slf7,u14\]
    artdaq-v2_03_02 \[s46,s47,s48,s50\]-\[e10,e14\] \[debug,prof\]

## *artdaq* version:“v2_03_02”

### New features:

-   none

### Bug fixes and Improvements:

-   Bug \#17514: artdaq does not work with s50!

### Operational changes:

-   none

### Known issues:

-   none

## Dependent Package Notes

-   [[Artdaq_core_Release_Notes_10708\|artdaq_core v1_07_08]]
-   [[artdaq-utilities:Artdaq_utilities_Release_Notes_10204\|artdaq_utilities
    v1_02_04]]
-   [[art:Release_Notes_20703\|art v2_07_03]]
-   [[art:Release_Notes_20603\|art v2_06_03]]
-   [[art:Release_Notes_20602\|art v2_06_02]]
-   [[art:Release_Notes_20601\|art v2_06_01]]
-   *cetbuildtools* v5_08_01
-   mpich v3_2\_0c
-   xmlrpc_c v1_39_10b
-   smc_compiler v6_6\_0

## Install Instructions

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-2.03.02 s46-e10 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-2.03.02 s46-e10 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir>
    <other CET-supported OS codes> artdaq-2.03.02
    <other sX-eY combinations> \<prof\|debug\>’</code>
