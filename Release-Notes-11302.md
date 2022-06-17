# *artdaq* Release Notes 1.13.02 (21-Sep-2016)

## Introduction

This version of *artdaq* introduces the Transfer plugin system for
Online Monitoring.

Through *artdaq_core* v1_05_07, this version of *artdaq* can be built
against *art* v2_03_00 (s41), v2_01_02 (s35), v1_17_08 (s34), or
v1_17_03 (s21). It can also be built with *gcc* v4_9\_3a (e10) or
v4_9\_3 (e9).

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e10:s35:eth*.

## Reference

-   Previous version’s [[Release Notes 1.13.01\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_13_02
    (or use pullProducts ${product_dir} \[slf6,slf7,d13,d14,u14\]
    artdaq-v1_13_02 \[s21,s34,s35,s41\]-\[e9,e10\] \[debug,prof\] \#Not
    all combinations are supported)

## External Package Changes

-   [artdaq_core
    v1_05_07](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10507)
-   [artdaq_utilities
    v1_00_09](https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq_utilities_Release_Notes_10009)

## *artdaq* version:“v1_13_02”

### New features:

-   Feature \#13903: Configurable buffer depths in
    CommandableFragmentGenerator
-   Feature \#13716: Make it possible an experiment to filter on the
    events artdaq sends out to its monitoring art process(es)
-   Feature \#13431: Enable art processes which use the TransferInput
    source to begin monitoring in the middle of a DAQ run
-   Feature \#13430: Replace the monitoring aggregator with a dispatcher

### Bug fixes:

-   Bug \#13902: art cannot be built alongside artdaq
-   Bug \#11057: Fix the reporting of the output wait time in the
    BoardReader
-   Bug \#13714: Build fails when using s41 (art v2_03_00)

### Operational changes:

-   none

### Known issues:

-   none

## Dependent Package Notes

-   *artdaq_core* v1_05_07
-   *cetbuildtools* v5_04_03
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
    artdaq-1.13.02 s35-e10 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.13.02 s35-e10 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir>
    <other CET-supported OS codes> artdaq-1.13.02
    <other sX-eY combinations> \<prof\|debug\>’</code>
