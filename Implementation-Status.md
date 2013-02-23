**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Buildbot]]** | **[[Acknowledgements]]**

NOTE: This wiki is work-in-progress.

## Introduction

This section aims to provide an overview of what things are currently
implemented and what work is still in progress.

## Things that work

### libtizonia (the base component library)

__Base profile__ communication:
- Direct buffer passing between IL Client and components is working.
- port enable, disable and flush of non-tunneled ports are implemented.

__Interop profile__ communication:
- Buffer passing between tunneled components is working.
- port enable, disable and flush of tunneled ports are implemented.

All *IL Commands* are implemented, including `OMX_CommandMarkBuffer`

### IL 1.2 specific features and updates

__IL 1.2 dynamic buffer allocation__, (a.k.a. no pre-announcements mode) is implemented.

__IL 1.2 slaving behaviour of port settings__ (see IL 1.2 section 3.5) is implemented.

__IL 1.2 updated flush behaviour__, is implemented.

__IL 1.2 removal of OMX_StateInvalid__ is complete.

__IL 1.2 Event Handler updates__, are implemented.

__IL 1.2 ability to cancel pending commands__, i.e. `OMX_ErrorCommandCanceled` etc. from the IL 1.2 section 3.2.2.2 is %80 complete. Cancelation use cases related to buffer sharing are the only ones not supported yet.

__IL 1.2 introduction of tunneled port status in order to eliminate race conditions__ is not implemented yet.

__IL 1.2 updated error codes__. This is (for the most part) implemented.


## libtizcore

All the IL Core APIs are implemented except for the IL Core extensions API (see [[libtizcore]]).


### Work in progress

*Resource Management* is still work in progress. The implementation of the
 Resource Management framework is complete (the `tizrmd` daemon and
 `libtizrmproxy` client library). The integration of the client library within
 the `libtizonia` base component library is still in progress (e.g. transitions
 to/from `OMX_WaitForResources` are not happening just yet).

## Skema (test execution framework)

Skema currently supports execution of OpenMAX IL graphs of tunnelled
components. Support for execution of test cases with components in Base profile
is not implemented yet.



