# *artdaq* Release Notes 1.12.12 (17-Aug-2015)

## Introduction

This version of *artdaq* primarily serves as an upgrade of dependent
packages. No *artdaq* code has changed since v1_12_11, but through
*artdaq_core* v1_04_17, *art* v1_15_02 is now supported.

Through *artdaq_core* v1_04_17, this version of *artdaq* can be built
against *art* v1_15_02 (s15), v1_14_02 (s11) or v1_13_02 (s8). It can
also be built with *gcc* v4_9\_1 (e6) or v4_9\_2 (e7) \[both use
-std=c++1y\].

The initial builds on SciSoft include e7:s15 and e7:s11 builds.

Also, artdaq can be built with the Infiniband or Ethernet MPI libraries,
and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e7:s15:eth*.

## Reference

-   Previous version’s [[Release Notes 1.12.11\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_12_12
    (or use pullProducts ${product_dir} slf6 artdaq-v1_12_12
    \[s8,s11,s15\]-\[e6,e7\] \[debug,prof\]
-   Nodes where this release has been deployed:

## External Package Changes

-   [artdaq_core
    v1_04_17](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10417)
-   [artdaq_utilities
    v1_00_00](https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq_utilities_Release_Notes_10000)
    -   [art
        v1_15_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11502)
    -   mpich has been updated from v3_1\_2a to v3_1\_4
    -   xmlrpc_c has been updated from v1_25_30a to v1_33_16

## *artdaq* version:“v1_12_12”

### New features:

-   none

### Bug fixes:

-   none

### Operational changes:

-   The “Plugins” directory has been moved to the new *artdaq_utlities*
    product, which *artdaq* now depends on. This change was made to
    simplify the creation of metric monitoring plugins that depend on
    third-party libraries (such as the
    [[artdaq-utilities:Artdaq-ganglia-plugin]]). To help illustrate
    the inter-dependence of the various artdaq-related software
    packages, a sample diagram is attached to this Wiki page.

### Known issues:

-   none

## Dependent Package Notes

-   [artdaq_core
    v1_04_17](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10417)
-   [art
    v1_15_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11502)
-   [art
    v1_14_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11402)
-   [art
    v1_13_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11302)
-   *cetbuildtools* v4_12_06

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.12 s11-e7 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.12 s11-e7 debug’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.12 <other sX-eY combinations> \<prof\|debug\>’</code>
