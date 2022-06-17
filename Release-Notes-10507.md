# *artdaq* Release Notes 1.05.07 (11-Feb-2014)

-   Previous version’s [[Release Notes 1.05.06\|release notes]]
-   Downloads: http://oink.fnal.gov/distro/packages/artdaq/

## External Package Changes

-   none

## *artdaq* version:“v1_05_07”

### New features:

### Bug fixes:

-   Issue \#5324: \[DS-50\] Run 7133 had a 26 GB file at the end of the
    run
    -   The problem was that the automatic pause and resume did not
        handle cases in which one of the DAQ processes was busy when the
        XMLRPC command was sent. The fix was to retry a failed command
        (up to 5 retries over the course of 10 seconds).

### Known issues:
