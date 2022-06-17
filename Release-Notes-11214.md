# *artdaq* Release Notes 1.12.14 (23-Nov-2015)

## Introduction

This version of *artdaq* primarily serves to update products that
*artdaq* depends upon.

Through *artdaq_core* v1_04_23, this version of *artdaq* can be built
against *art* v1_17_03 (s21), v1_15_02 (s15), or v1_14_02 (s11). It can
also be built with *gcc* v4_9\_3 (e9), v4_9\_2 (e7) \[using
-std=c+<u>14\], or v4_9\_1 (e6) \[using -std=c</u>+1y\].

The initial builds on SciSoft include e9:s21 builds.

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e7:s15:eth*.

## Reference

-   Previous version’s [[Release Notes 1.12.13\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_12_14
    (or use pullProducts ${product_dir} \[slf6,slf7,d13,d14,u14\]
    artdaq-v1_12_14 \[s8,s11,s15\]-\[e6,e7\] \[debug,prof\]
-   Nodes where this release has been deployed:

## External Package Changes

-   [artdaq_core
    v1_04_23](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10423)
    -   [art
        v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11703)
-   [artdaq_utilities
    v1_00_04](https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq_utilities_Release_Notes_10004)

## *artdaq* version:“v1_12_14”

### New features:

-   none

### Bug fixes:

-   none

### Operational changes:

-   Internal changes to the OutputModules (BinaryMPIOutput,
    BinaryFileOutput, RootMPIOutput due to an interface change in
    *art*’s OutputModule
-   Change get_pset_keys to get_pset_names in MetricManager.cc

### Known issues:

-   <span style="color:red;">Breaking Change:</span> Users **MUST** add
    “errorOnFailureToPut: true \# or false” to their EventBuilder
    services.scheduler configuration block

## Dependent Package Notes

-   [artdaq_core
    v1_04_23](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10423)
-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11703)
-   [art
    v1_15_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11502)
-   [art
    v1_14_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11402)
-   *cetbuildtools* v4_17_01

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.14 s15-e7 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.14 s15-e7 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir>
    <other CET-supported OS codes> artdaq-1.12.14
    <other sX-eY combinations> \<prof\|debug\>’</code>
