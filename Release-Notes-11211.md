# *artdaq* Release Notes 1.12.11 (10-Jul-2015)

## Introduction

This version of *artdaq* includes a number of enhancements and bug
fixes, as described below.

Through *artdaq_core* v1_04_16, this version of *artdaq* can be built
against *art* v1_15_01 (s14), v1_14_03 (s12), v1_14_02 (s11), v1_13_02
(s8), or v1_13_01 (s7). It can also be built with *gcc* v4_9\_1 (e6) or
v4_9\_2 (e7) \[both use -std=c++1y\]. <span style="color:red;">However,
Please Note</span> that data files written by *artdaq* when using *art*
v1_15_01 or v1_14_04 can not be read back, so these builds of *art*
should be avoided.

The initial builds on SciSoft include e7:s8 and e7:s11 builds.

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e7:s11:eth*.

## Reference

-   Previous version’s [[Release Notes 1.12.10\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_12_11
-   Nodes where this release has been deployed:

## External Package Changes

-   [artdaq_core
    v1_04_16](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10416)
    -   [art
        v1_15_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11501)
    -   [art
        v1_14_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11403)

## *artdaq* version:“v1_12_11”

### New features:

-   Issue \#9771: Improve the reporting of problems when various
    exceptional conditions occur
-   Issue \#7917: Triggered Board Reader: A Board Reader that only sends
    fragments upon request
-   Issue \#8590: Look into using messages between BoardReaders as a way
    to trigger readout
-   Issue \#9044: Modify the XMLRPC server code inside the DAQ
    applications to release their sockets more quickly after an abrupt
    shutdown
-   Issue \#9772: Use TRACE to print out debug statements in R/SHandles
    instead of Debug macro(s)
-   Issue \#8441: Changes necessary to build against art Canopus while
    continuing to support older art versions

### Bug fixes:

-   Issue \#9004: Ganglia metrics values should to go zero when a run is
    paused
-   Issue \#8716: Ganglia metric plugin handling of EventStore
    run_id.subrun_id
    -   The fixes for these two issues involved some amount of
        re-working the division of labor between classes in *artdaq* and
        *artdaq_ganglia_plugin*.

### Operational changes:

-   none

### Known issues:

-   <span style="color:red;">The use of *art* v1_15_01 or v1_14_03 in
    *artdaq* creates data files that we are not able to read
    back.</span> This will be fixed in an upcoming release of *art*.

## Dependent Package Notes

-   [artdaq_core
    v1_04_16](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10416)
-   [art
    v1_14_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11402)
-   [art
    v1_13_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11302)
-   [art
    v1_13_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11301)
-   *cetbuildtools* v4_12_05

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.11 s11-e7 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.11 s11-e7 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.11 <other sX-eY combinations> \<prof\|debug\>’</code>
