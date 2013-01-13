**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Acknowledgements]]**

NOTE: This wiki is work-in-progress.

## Introduction

Since Tizonia OpenMAX IL is currently a work in progress, this section aims to
provide an overview of what things are the currently implemented and what
things are still missing. This section is written in the context of the OpenMAX
IL 1.2 provisional specification.

## libtizonia

### Things that work

*Base* profile communication:
- Direct buffer passing between IL Client and component,
- port enable, disable and flush of non-tunneled ports

*Interop* profile communication:
- Buffer passing between tunneled components,
- port enable, disable and flush of tunneled ports

All *IL Commands* are implemented, including `OMX_CommandMarkBuffer`


### Work in progress / things that do not work as intented yet

*Resource Management* is still work in progress. The implementation of the
 Resource Management framework is complete (`tizrmd` server and
 `libtizrmproxy` client library). The integration of the client library within
 `libtizonia` is still in progress (e.g. transitions to/from `OMX_WaitForResources`
  are not happening yet).

### IL 1.2 specific features/updates

__IL 1.2 Dynamic buffer allocation__, (a.k.a. no pre-announcements mode) is implemented.

__IL 1.2 Slaving Behaviour for port settings__ (see IL 1.2 section 3.5) is implemented.

__IL 1.2 updated flush behaviour__, is implemented.

__IL 1.2 removal of OMX_StateInvalid__ is complete.

__IL 1.2 Event Handler updates__, are implemented.

__IL 1.2 ability to cancel (some) pending commands__, i.e. `OMX_ErrorCommandCanceled` etc. from IL 1.2 section 3.2.2.2 is %50 complete.

__IL 1.2 introduction of tunneled port status in order to eliminate race conditions__ is not implemented yet.


## libtizcore

See [[libtizcore]]
