# *artdaq* Release Notes 1.13.00 (17-Jun-2016)

## Introduction

This version of *artdaq* primarily serves to update products that
*artdaq* depends upon.

Through *artdaq_core* v1_05_00, this version of *artdaq* can be built
against *art* v2_01_02 (s35), v1_17_08 (s34), or v1_17_03 (s21). It can
also be built with *gcc* v4_9\_3a (e10) or v4_9\_3 (e9).

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e9:s21:eth*.

## Reference

-   Previous version’s [[Release Notes 1.12.16\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_13_00
    (or use pullProducts ${product_dir} \[slf6,slf7,d13,d14,u14\]
    artdaq-v1_13_00 \[s21,s34,s35\]-\[e9,e10\] \[debug,prof\]

## External Package Changes

-   [artdaq_core
    v1_05_00](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10500)
-   [artdaq_utilities
    v1_00_07](https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq_utilities_Release_Notes_10007)

## *artdaq* version:“v1_13_00”

### New features:

-   Feature \#13305 - Modifications to support the running of multiple
    disk-writing Aggregators

### Bug fixes:

-   none

### Operational changes:

-   none

### Known issues:

-   none

## Dependent Package Notes

-   *artdaq_core* v1_05_00
-   *cetbuildtools* v5_04_01
-   mpich v3_2\_0
-   xmlrpc_c v1_39_07

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.13.00 s21-e9 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.13.00 s21-e9 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir>
    <other CET-supported OS codes> artdaq-1.13.00
    <other sX-eY combinations> \<prof\|debug\>’</code>
