# *artdaq* Release Notes 1.13.03 (07-Nov-2016)

## Introduction

This version of *artdaq* includes improvements to the Transfer Plugins,
some segfault fixes and an initial implementation of the
RSockets/SSockets classes (part of extending the Transfer Plugin
interface to data transport).

Through *artdaq_core* v1_05_09, this version of *artdaq* can be built
against *art* v2_05_00 (s43), v2_03_00 (s41), or v2_01_02 (s35). It can
be built with *gcc* v4_9\_3a (e10).

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e10:s35:eth*.

## Reference

-   Previous version’s [[Release Notes 1.13.02\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_13_03
    (or use pullProducts ${product_dir} \[slf6,slf7,d13,d14,u14\]
    artdaq-v1_13_03 \[s35,s41,s43\]-e10 \[debug,prof\] \#Not all
    combinations are supported)

## External Package Changes

-   [artdaq_core
    v1_05_09](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10507)
-   [artdaq_utilities
    v1_00_10](https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq_utilities_Release_Notes_10010)

## *artdaq* version:“v1_13_03”

### New features:

-   Started clarifying various error messages (Issue \#13389)
-   Initial support (developer preview) of Socket-based data transfer

### Bug fixes and Improvements:

-   Updates to the internal logic around TransferPlugins

### Operational changes:

-   none

### Known issues:

-   none

## Dependent Package Notes

-   *artdaq_core* v1_05_09
-   *cetbuildtools* v5_04_03
-   mpich v3_2\_0
-   xmlrpc_c v1_39_10 (updated from v1_13_07)
-   smc_compiler v6_6\_0 (updated from v6_1\_0)

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.13.03 s35-e10 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.13.03 s35-e10 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir>
    <other CET-supported OS codes> artdaq-1.13.03
    <other sX-eY combinations> \<prof\|debug\>’</code>
