**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Buildbot]]** | **[[Acknowledgements]]**

NOTE: This wiki is work-in-progress.

## Introduction

This section aims to provide an overview of what things are currently
implemented and what work is still in progress.

## Things that work

### libtizonia (the base component library)

__Base Profile__
- Direct buffer passing between IL Client and components is implemented.
- All commands, including port enable, disable and flush of non-tunneled ports
  are implemented. `OMX_CommandMarkBuffer` is also implemented.

__Interop Profile__
- Buffer passing between tunneled components is implemented.
- All commands, including port enable, disable and flush of tunneled ports are
  implemented. `OMX_CommandMarkBuffer` is also implemented.
- Resource management is still work in progress (see below).


### IL 1.2 specific features and updates

#### Dynamic buffer allocation (a.k.a. no pre-announcements mode)

This feature is implemented. In addition to the mandatory behaviour specified
in the provisional standard, dynamic buffer allocation can be enabled or
disabled (default behaviour) on a per-port basis, in a couple of ways:

- Using static configuration via the Tizonia configuration file `tizrc`, e.g:

    OMX.Aratelia.audio_encoder.mp3.preannouncements_disabled.port0 = false
    OMX.Aratelia.audio_encoder.mp3.preannouncements_disabled.port1 = true

- At run-time, using the `OMX_TizoniaIndexParamBufferPreAnnouncementsMode`
  extension defined in
  [OMX_TizoniaExt.h](https://github.com/tizonia/tizonia-openmax-il/blob/master/include/omxil-1.2/OMX_TizoniaExt.h)

    /**
     * Extension index used to select or deselect the buffer pre-announcements
     * feature on a particular port.
     */
    #define OMX_TizoniaIndexParamBufferPreAnnouncementsMode 0x7F000001
    
    /** 
     * The name of the pre-announcements mode extension.
     */
    #define OMX_TIZONIA_INDEX_PARAM_BUFFER_PREANNOUNCEMENTSMODE     \
      "OMX.Tizonia.index.param.preannouncementsmode"
    
    typedef struct OMX_TIZONIA_PARAM_BUFFER_PREANNOUNCEMENTSMODETYPE
    {
      OMX_U32 nSize;
      OMX_VERSIONTYPE nVersion;
      OMX_U32 nPortIndex;
      OMX_BOOL bEnabled;
    } OMX_TIZONIA_PARAM_BUFFER_PREANNOUNCEMENTSMODETYPE;


#### Slaving behaviour of port settings (IL 1.2 section 3.5) 

This feature is also implemented.

#### Updated flush behaviour

Done.

#### Removal of OMX_StateInvalid

Done.

#### Event Handler updates

Done.

#### Ability to cancel pending commands

i.e. `OMX_ErrorCommandCanceled` etc. from IL 1.2 spec, Section 3.2.2.2. The
implementation of this feature may be considered 80% complete. Cancellation
use-cases related to Buffer Sharing are the only ones not supported at the time
of writing (no support for IL Buffer Sharing yet).

#### Tunneled port status and  FSM updates

This refers to the adjustments introduced in the IL state machine in order to
avoid the known race conditions, specially during tunneled communication (see
Section 3.1.3.12 `OMX_PARAM_PORTDEFINITIONTYPE`). One of the most important
changes is the addition of `OMX_SetConfig (OMX_IndexConfigTunneledPortStatus)`
during the following scenarios:

- `OMX_StateLoaded` -> `OMX_StateIdle`
- `OMX_StateIdle` -> `OMX_StateExecuting`
- Port enable and port disable.

Initial support for `OMX_SetConfig (OMX_IndexConfigTunneledPortStatus)` during
the component transitions `OMX_StateLoaded` -> `OMX_StateIdle` and
`OMX_StateIdle` -> `OMX_StateExecuting` has been added recently. Implementation
is in progress to add support also during port enable/disable.

#### Updated error codes

This is (for the most part) implemented.


## libtizcore

All the IL Core APIs are implemented except for the IL Core extensions API (see [[libtizcore]]).


### Resource Management framework

*Resource Management* is still work in progress. The implementation of the
 Resource Management framework is complete (the `tizrmd` daemon and
 `libtizrmproxy` client library). The integration of the client library within
 the `libtizonia` base component library is still in progress (e.g. transitions
 to/from `OMX_WaitForResources` are not happening just yet).

## Skema (test execution framework)

`Skema` currently supports execution of OpenMAX IL graphs of tunnelled
components. Support for execution of test cases with components in Base profile
is not implemented yet. Some basic functionality is also still work in progress
(e.g. proper reporting of failed XML instructions and test steps, etc).



