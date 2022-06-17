# *artdaq* Release Notes 1.12.09 (04-May-2015)

## Introduction

This version of *artdaq* includes a number of enhancements and bug
fixes, as described below.

Through *artdaq_core* v1_04_11, this version of *artdaq* can be built
against *art* v1_13_02 (s8), *art* v1_13_01 (s7), or v1_12_05 (s6). It
can also be built with *gcc* v4_9\_1 (e6) or v4_9\_2 (e7) \[both use
-std=c++1y\].

The initial builds on SciSoft include e6:s6, e6:s7, e7:s7, and e7:s8
builds.

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e7:s8:eth*.

## Reference

-   Previous version’s [[Release Notes 1.12.08\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_12_09
-   Nodes where this release has been deployed:
    -   04-May-2015: dsfr6 (FNAL), lbne35t-gateway01

## External Package Changes

-   [artdaq_core
    v1_04_11](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10411)
    -   [art
        v1_13_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11302)

## *artdaq* version:“v1_12_09”

### New features:

-   Issue \#8579: Catch boost exceptions thrown in FragmentGenerator
    getNext methods \[LArIAT\]
-   Issue \#8585: Add reporting of subrun number and the number of
    incomplete events \[LBNE 35t\]
-   Issue \#8587: Add ability to specify experiment-specific Message
    Facility configuration \[LBNE 35t\]
-   Issue \#8588: Support metrics reporting from FragmentGenerator
    derived classes
-   Issue \#8589: Add a fragment counter metric to BoardReaderCore
    \[LBNE 35t\]
-   Issue \#8590: Develop infrastructure for internally triggering
    fragment generation \[OtS DAQ\]

### Bug fixes:

-   Issue \#8580: Default metric names that included a board ID were
    garbled
-   Issue \#8581: “Report” requests to Aggregators and EventBuilders
    before initialization would crash the system
-   Issue \#8582: File size testing is happening too frequently \[LBNE
    35t\]
-   Issue \#8584: In both Aggregators and EventBuilders, metrics values
    were not being reported as zero between runs \[LBNE 35t, DS-50\]

### Operational changes:

-   Issue \#8586: Remove Perf statistics gathering to help avoid crashes
    \[LBNE 35t\]

### Known issues:

-   <span style="color:red;">Breaking Change:</span> EventStore
    constructors were modified to accept a ParameterSet with specified
    configuration parameter values, and this reduced the number of
    constructor arguments.
-   The MetricManager initialize() and sendMetrics() methods were
    modified to accept additional arguments (metric name prefix and flag
    to turn on the addition of the prefix, respectively). Both of these
    new arguments have default values, so existing code should not need
    to change.

## Dependent Package Notes

-   [artdaq_core
    v1_04_11](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10411)
-   [art
    v1_13_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11302)
-   [art
    v1_13_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11301)
-   [art
    v1_12_05](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11205)
-   *cetbuildtools* v4_09_02

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.09 s8-e7 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.09 s8-e7 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.09 <other sX-eY combinations> \<prof\|debug\>’</code>
