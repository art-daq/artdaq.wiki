# *artdaq* Release Notes 1.12.03 (26-Sep-2014)

This version of *artdaq* can be built against *art* v1_12_01, v1_11_03,
or v1_10_00b (through *artdaq_core* v1_04_05). However, the standard
distributions available from scisoft.fnal.gov only include builds with
*art* v1_12_01 and v1_11_03.

It can also be build with *gcc* v4_9\_1 or v4_8\_2. However, the
distributions available from scisoft.fnal.gov only include builds with
*gcc* v4_9\_1.

For reference, the *e6* qualifier indicates *gcc* v4_9\_1, and *e5*
indicates *gcc* v4_8\_2.

The *s5* qualifier indicates *art* v1_12_00, *s4* indicates *art*
v1_11_03, and *s3* indicates *art* v1_10_00b.

Valid combinations of these two types of qualifiers are *e6:s5*,
*e6:s4*, *e5:s5*, *e5:s4*, and *e5:s3*.

And of course, *artdaq* can be built with the Infiniband or Ethernet MPI
libraries, and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e6:s5:ib*.

-   Previous version’s [[Release Notes 1.12.02\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_12_03
-   Nodes where this release has been deployed:
    -   ds50.fnal.gov

## External Package Changes

-   [artdaq_core
    v1_04_05](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10405)
    -   [art
        v1_12_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11201)

## *artdaq* version:“v1_12_03”

There have been a number of changes in the v1_12_xx series of *artdaq*,
and it has not always been easy to keep track of them. So, the notes
here attempt to cover all of the changes since v1_11_00. Interested
readers should also check the changes described in the *artdaq_core*
v1_04_05 release notes (link above) since those naturally affect
*artdaq*.

### New features:

-   Changes were made to CMakeLists.txt files, setup_for_development,
    and product_deps to keep up with the latest *cetbuildtools* version.
-   The Utilities classes (SimpleLookupPolicy and TimeUtils) were moved
    from the *artdaq* package into *artdaq_core*.
    -   This was needed in order to split *ds50daq* into two packages
        (Issue \#6192: Move the data format classes to a separate
        package so that darkart would not need to depend on ds50daq)
-   The RHandles and SHandles classes were modified as part of making
    the speed improvements in artdaq::Fragment.
    -   This is part of Issue \#4655: Possible performance enhancement
        to Fragment
    -   Functionality was also added to the s_r\_handles unit test as
        part of the fragment speedup.
-   The raw_event_queue_reader unit test has been re-enabled thanks to
    fixes from Chris to work with *art* v1_11_03.

### Bug fixes:

-   Issue \#7062: Allow small values for the number of events in a
    subrun
    -   AggregatorCore was modified to support small values for the
        number or events or time in a subrun

### Operational changes:

-   none

### Known issues:

-   <span style="color:red;">When running full *artdaq* systems in the
    *artdaq_demo*, *lbne_artdaq*, or *mu2e_artdaq*, we’ve found that
    both the disk-writing and onling monitoring Aggregators crash when
    they see their first event.</span> This issue is under investigation
    (Issues \#7114 and \#7115).
-   <span style="color:red;">When we try to examine the package version
    and build time information in data written with earlier versions of
    *artdaq*, there are problems because the necessary information is
    not in the ROOT dictionary.</span> This is under investigation
    (Issue \#7125).
-   Developers that are updating experiment-based packages to this
    release and starting to use *cetbuildtools* v4_01_xx for the first
    time should take a look at the changes that are needed for the newer
    *cetbuildtools* that are listed
    [here](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10303).

## Dependent Package Notes

-   [artdaq_core
    v1_04_05](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10405)
-   [art
    v1_12_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11201)
-   [art
    v1_11_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11103)
-   [art
    v1_10_00b](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11000b)
-   *gcc* v4_9\_1
-   *cetbuildtools* v4_02_02
