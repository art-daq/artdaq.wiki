# *artdaq* Release Notes 1.08.00 (15-May-2014)

This version of *artdaq* is the first to depend on TRACE (v3_03_02).

-   Previous version’s [[Release Notes 1.07.01\|release notes]]
-   Downloads: http://oink.fnal.gov/distro/packages/artdaq
-   Nodes where this release has been deployed:
    -   15-May-2014: dsfr1, dsfr6, ds50ws.fnal.gov, ds50.fnal.gov

## External Package Changes

-   TRACE v3_03_02 - TRACE needs to be installed along with *artdaq*
    v1_00_08. It can be downloaded from here:
    http://oink.fnal.gov/distro/packages/TRACE

## *artdaq* version:“v1_08_00”

### New features:

-   Issue \#6160: Provide support for adding package version and build
    time information to the Run data products in raw data files
-   Issue \#5965: Add trace to artdaq

### Bug fixes:

-   none

### Operational changes:

-   Issue \#6259: Add the subrun number to Aggregator and EventBuilder
    status messages

### Known issues:

-   TRACE v3_03_02 needs to be installed along with this version of
    *artdaq*.

## Usage notes

To enable the use of TRACE, the following steps can be used (before
starting *artdaq*):

-   <code>‘export TRACE_NAME=artdaq’</code>
-   <code>‘tlvlM -n artdaq 0xffffffffffffffff’</code> (or whatever mask
    is desired)

To see the trace messages after running *artdaq*:

-   <code>‘tshow -n artdaq’</code>

More complete TRACE documentation is available
[here](https://cdcvs.fnal.gov/redmine/projects/trace/repository/show/doc)
(for example, see the users guide).
