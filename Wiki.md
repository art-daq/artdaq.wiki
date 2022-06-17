{{toc}}

# Overview

Project for the development of the artdaq data acquisition toolkit.

The toolkit currently provides functionality for data transfer, event
building, event reconstruction and analysis (using the [art analysis
framework](https://cdcvs.fnal.gov/redmine/projects/art/wiki) ), process
management, system and process state behavior, control messaging, local
message logging (status and error messages), DAQ process and art module
[configuration](https://cdcvs.fnal.gov/redmine/projects/fhicl/wiki), and
the writing of event data to disk in ROOT format.

This wiki is primarily useful for developers of the artdaq package
itself (as opposed to developers who are assembling a DAQ using artdaq
components). To learn how to combine artdaq components into a
functioning DAQ system, take a look at the [artdaq-demo
wiki](https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/wiki)

# For Users

## [[Release Notes]]

## [[Common Errors and their Meanings]]

## [*artdaq* Doxygen API Documentation](https://artdaq.fnal.gov/Doxygen/index.html)

## [[Migrating to artdaq v3_09_00]]

## [[Migrating to artdaq v3_08_00]]

## [[Building-block classes]]

### [[BoardReader Overview]]

### [[Data fragment generation]]

### [[Data fragment formatting]]

### [[Event processing (ART modules)]]

### [[Online Monitoring]]

## Usage notes

### [[Example FHiCL file]]

### [[Running artdaqDriver]]

### [[Message Logging and TRACEing]] - Best practices

-   [[driver.cc configuration parameters]]
-   Or [[detailed overview]]

## [artdaq-demo wiki](https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/wiki) - [[artdaq-demo:The artdaq-demo Examples]]

## [[Artdaq (experiment) installations]]

# [[For developers]] \<- this is a link

## [LXR code browser for artdaq](http://cdcvs.fnal.gov/lxr/artdaq/source)

## [LXR code browser for art](http://cdcvs.fnal.gov/lxr/art/source)

[[routing manager communication flow]]

[[issues with shallow buffer switches]]

[[view metrics with jupyterlab]]

[[Copying artdaq-related UPS products to CVMFS]]

[[Performance studies]]

[[10 G switch - Mellanox v Cisco]]

[[artdaq bundle dependency diagrams]]

[[Diagram of how the aggregator processes fragments (artdaq
v1.13.00)]]

[[Chants which allow you to run artdaq-demo installed under another
user account]]

[[Improvements to monitoring]]

[[Thoughts on artdaq interfaces]]

[[Investigation of Memory Leak in NetMonInput]]

[[February 9, 2016 discussion notes]] (questions from Wes for
ICARUS-artdaq)

[[Investigation of MPICH Async IO]]

[[November 2014 discussion notes]] (e.g. use of nodejs, integration
with XDAQ)

[[Package splitting ideas]]

[[Proposed Fragment.hh]]

[[Build a non-OFED mvapich and use it]]

[Computing Quotes
Spreadsheet](https://docs.google.com/spreadsheets/d/1z0zVKLUR2DxYZbYUIKyZQ9HG9EvnlxM0vNGcw7sVkXI/edit?usp=sharing)

[test link to google
slide](https://docs.google.com/presentation/d/1x74yWkrOomSez2RlOx71pmdSdsuh8WRww3i0UczhAxs/edit?usp=sharing)

## System configuration notes

-   [[DarkSide-50 disk writing lessons]]
