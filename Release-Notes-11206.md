# *artdaq* Release Notes 1.12.06 (17-Jan-2015)

## Introduction

This release is the first to have DAQ monitoring metrics (e.g. using
Ganglia). Please see the [online monitoring
notes](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Online_Monitoring)
for information on how to enable metrics reporting.

This version of *artdaq* can be built against *art* v1_12_05, v1_12_04,
or v1_11_03 (through *artdaq_core* v1_04_09). However, the standard
distributions available from scisoft.fnal.gov only include builds with
*art* v1_12_05 and v1_12_04.

It can also be build with *gcc* v4_9\_1 or v4_8\_2. However, the
distributions available from scisoft.fnal.gov primarily include builds
with *gcc* v4_9\_1.

For reference, the *e6* qualifier indicates *gcc* v4_9\_1, and *e5*
indicates *gcc* v4_8\_2.

The *s6* qualifier indicates *art* v1_12_05, *s4* indicates *art*
v1_12_04, and *s4* indicates *art* v1_11_03.

Valid combinations of these two types of qualifiers are *e6:s6*,
*e6:s5*, *e6:s4*, *e5:s6*, *e5:s5*, and *e5:s4*.

And of course, *artdaq* can be built with the Infiniband or Ethernet MPI
libraries, and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e6:s6:eth*.

## Reference

-   Previous version’s [[Release Notes 1.12.05\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_12_06
-   Nodes where this release has been deployed:
    -   02-Mar-2015: dsfr1 (LNGS)
    -   19-Jan-2015: dsfr6 (FNAL), ds50.fnal.gov,
        lbne35t-gateway01.fnal.gov, dsfr5 (LNGS)

## External Package Changes

-   [artdaq_core
    v1_04_09](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10409)
    -   [art
        v1_12_05](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11205)

## *artdaq* version:“v1_12_06”

### New features:

-   Issue \#5979: Provide DAQ monitoring similar to what is done with
    Ganglia for NOvA DAQ
    -   Several changes have been made to *artdaq* and *artdaq_core* to
        provide this functionality. The way that this was implemented
        separates out the collection and reporting of the DAQ statistics
        from the tool that is used to display them. At the moment,
        Ganglia, Graphite, and file-based plugins are available for
        displaying the monitoring data. A separate software package is
        used for the Ganglia plugin, but the Graphite and file-metric
        plugins are included in *artdaq*. These changes were tested
        rather thoroughly on the DarkSide-50 teststand at Fermilab using
        the Ganglia plugin.
    -   See
        https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Online_Monitoring
-   Issue \#7647: Provide over-ridable method calls before mutex locking
    in CommandableFragmentGenerator StopCmd and PauseCmd methods

### Bug fixes:

-   See the [artdaq_core
    v1_04_09](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10409)
    release notes.

### Operational changes:

-   none.

### Known issues:

-   none

## Dependent Package Notes

-   [artdaq_core
    v1_04_09](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10409)
-   [art
    v1_12_05](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11205)
-   [art
    v1_12_04](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11204)
-   [art
    v1_11_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11103)
-   *ROOT* v5_34_23
-   *gcc* v4_9\_1
-   *cetbuildtools* v4_03_03

To install this version of *artdaq* on a new machine, you can use the
following steps:

-   download the <code>pullProducts</code> script from
    http://scisoft.fnal.gov/scisoft/bundles/tools
-   <code>‘chmod +x pullProducts’</code> (to make the script executable)
-   <code>‘cd <tarfile directory>’</code> (to avoid cluttering up the
    current directory with downloaded tarfiles)
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.06 s6-e6 prof’</code>
-   <code>‘<pathToScript>/pullProducts <product_topdir> slf6
    artdaq-1.12.06 s6-e6 debug’</code>
