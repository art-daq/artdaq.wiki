# *artdaq* Release Notes 1.11.00 (04-Sep-2014)

This version of *artdaq* depends on *art* v1_10_00b (through
*artdaq_core* v1_02_01).

-   Previous version’s [[Release Notes 1.10.00\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_11_00
-   Nodes where this release has been deployed:
    -   none yet

## External Package Changes

-   [artdaq_core
    v1_02_01](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10201)
    -   [art
        v1_10_00b](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11000b)

## *artdaq* **v1_11_00**

### New features:

-   The ArtdaqBuildInfo ArtModule was modified to add information about
    the *artdaq_core* build version to the data stream. The
    PrintVersionInfo module was added.
    -   These are part of Issue \#6714: Provide version information of
        the lbne-raw-data package in data files

### Bug fixes:

-   Issue \#6435: Package version information is not being included
    after the first data file in a run

### Operational changes:

-   none

### Known issues:

-   <code>makeCommandableFragmentGenerator.cc</code> was changed to
    handle the move of the LibraryManager from *art* to *cetlib*. We
    took this opportunity to start using cet::BasicPluginFactory. This
    should not be an issue, but if problems crop up with the creation of
    FragmentGenerators in this new release, this change should be kept
    in mind.
-   <code>NetMonInput_source.cc</code>,
    <code>RawEventQueueReader</code>, and
    <code>raw_event_queue_reader_t</code> were updated to handle the
    replacement of art::PrincipalMaker with art::SourceHelper.
-   The raw_event_queue_reader_t unit test was commented out temporarily
    until the issues with building it with the new version of art, etc.
    can be worked out.
