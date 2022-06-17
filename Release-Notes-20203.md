# *artdaq* Release Notes 2.02.03 (22-May-2017)

## Introduction

This version of *artdaq* introduces the RoutingMaster functionality, and
reconfigures the Dispatcher Aggregator type to be a full-fledged “tier”
in the *artdaq* system.

This version of *artdaq* can be built against *art* v2_06_03 (s48)
,v2_06_02 (s47), or v2_06_01 (s46). It can be built with *gcc* v4_9\_3a
(e10) and *gcc* v6_3\_0 (e14).

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is *e10:s46*,
which implies the *eth* qualifier.

## Reference

-   Previous version’s [[Release Notes 2.02.01\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v2_02_03
    (or use pullProducts ${product_dir} \[slf6,slf7,u14\]
    artdaq-v2_02_03 \[s46,s47,s48\]-\[e10,e14\] \[debug,prof\]

## *artdaq* version:“v2_02_03”

### New features:

-   Feature \#16617: The *artdaq* RoutingMaster
-   Support \#16616: Document all methods and public members of artdaq
-   Feature \#16466: Add standalone Dispatcher process for OM testing
-   Support \#16132: Remove InFlightConfiguration_service
-   Feature \#15542: Allow configuration of multiple dispatchers

### Bug fixes and Improvements:

-   Bug \#16565: Make sure that RoutingMaster deals properly with
    missing sequence IDs (i.e. due to filtering)
-   Bug \#16213: Unable to run two data loggers in a 2x2x2 system
-   Bug \#15541: transfer_to_dispatcher should not be required

### Operational changes:

-   The \*Core and **App classes (**=BoardReader, EventBuilder, or
    Aggregator) have had MPI components removed and have been moved to
    artdaq/Application (was artdaq/Application/MPI2)

### Known issues:

-   none

## Dependent Package Notes

-   [[Artdaq_core_Release_Notes_10704\|artdaq_core v1_07_04]]
-   [[artdaq-utilities:Artdaq_utilities_Release_Notes_10203\|artdaq_utilities
    v1_02_03]]
-   [[art:Release_Notes_20603\|art v2_06_03]]
-   [[art:Release_Notes_20602\|art v2_06_02]]
-   [[art:Release_Notes_20601\|art v2_06_01]]
-   *cetbuildtools* v5_06_07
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
    artdaq-2.02.03 s46-e10 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-2.02.03 s46-e10 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir>
    <other CET-supported OS codes> artdaq-2.03.00
    <other sX-eY combinations> \<prof\|debug\>’</code>
