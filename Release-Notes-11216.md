# *artdaq* Release Notes 1.12.16 (04-May-2016)

## Introduction

This version of *artdaq* primarily serves to update products that
*artdaq* depends upon.

Through *artdaq_core* v1_04_29, this version of *artdaq* can be built
against *art* v1_18_05 (s31), v1_17_03 (s21), or v1_15_02 (s15). It can
also be built with *gcc* v4_9\_3 (e9), v4_9\_2 (e7), or v4_9\_1 (e6)
\[using -std=c++1y\].

The initial builds on SciSoft include e9:s21 builds.

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e9:s21:eth*.

## Reference

-   Previous version’s [[Release Notes 1.12.15\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_12_16
    (or use pullProducts ${product_dir} \[slf6,slf7,d13,d14,u14\]
    artdaq-v1_12_16 \[s15,s21,s31\]-\[e7,e9\] \[debug,prof\]
-   Nodes where this release has been deployed:

## External Package Changes

-   [artdaq_core
    v1_04_30](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10430)
    -   [art
        v1_18_05](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11805)
    -   [art
        v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11703)
-   [artdaq_utilities
    v1_00_06](https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq_utilities_Release_Notes_10006)

## *artdaq* version:“v1_12_16”

### New features:

-   Feature \#12521: Added delay before destroying MPI system on process
    failure to allow a stop transition
-   Feature \#12440: Time-window based triggering in
    TriggeredFragmentGenerator
-   Idea \#11878: Do-nothing filter which spins for a while then passes
    fragments on
-   Feature \#12523: EventBuilder should send timestamp with trigger
    message
-   Feature \#12524: Separate definitions of Trigger messages

### Bug fixes:

-   Bug \#12520: Basic sanity checks on pointers returned from
    FragmentGenerators
-   Bug \#12522: Memory leak in NetMonInput_source
-   Bug \#12136: EventBuilder shutdown transition fails from initialized
    state in artdaq v1_12_15

### Operational changes:

-   Removed instances of FragmentPtrs::reserve as FragmentPtrs is now a
    std::list which does not have a reserve method

### Known issues:

-   none

## Dependent Package Notes

-   [artdaq_core
    v1_04_30](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10430)
-   [art
    v1_18_05](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11805)
-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11703)
-   [art
    v1_15_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11502)
-   *cetbuildtools* v5_01_03

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.16 s21-e9 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.16 s21-e9 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir>
    <other CET-supported OS codes> artdaq-1.12.16
    <other sX-eY combinations> \<prof\|debug\>’</code>
