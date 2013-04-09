**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Buildbot]]** | **[[Acknowledgements]]**

## Skema test execution framework - An introduction

Skema is a test execution framework that lets you define and run OpenMAX IL tests *suites* using an easy-to-program XML syntax like [this](Mp3Playback101).

In Skema, a **suite** is a python module that has an associated XML script. The python module simply contains a small number of Python code needed by Skema to locate and execute the XML-based script. The associated XML script is the really important bit. It is used to **describe tests cases and the OpenMAX IL operations that will be executed in each test case**. For instance, in order to define a new test suite with a number of mp3 playback test cases, a  [Mp3Playback.xml](https://github.com/tizonia/skema/tree/master/skema/suites/Mp3Playback.xml) and a [Mp3Playback.py](https://github.com/tizonia/skema/tree/master/skema/suites/Mp3Playback.py) files would be produced.

Skema suites are placed under the [skema/skema/suites](https://github.com/tizonia/skema/tree/master/skema/suites) folder in Skema's repository. Whenever a XML suite is loaded and parsed, Skema **sequentially executes** each of the XML tags found in the script.

The *execution* of the XML tags is possible because each tag is automatically associated to a special Python module of the same name. Skema tries and loads these special *'XML tag'* python modules from the [skema/skema/tags](https://github.com/tizonia/skema/tree/master/skema/tags) folder in Skema's repository. An example of Skema XML tag is **OMX_SendCommand**. This is defined in [OMX_SendCommand.py](https://github.com/tizonia/skema/blob/master/skema/tags/OMX_SendCommand.py). When the

    <OMX_SetupTunnel outcomp="fr" outport="0" incomp="ad" inport="0" expect="OMX_ErrorNone"/> 

tag is parsed, the corresponding Python module `OMX_SendCommand.py` is loaded and interpreted. *Tag* modules use the [Ctypes](http://docs.python.org/2/library/ctypes.html)-based [omxil12.py](https://github.com/tizonia/skema/blob/master/skema/omxil12.py) library, to dynamically load the IL Core and access the IL API from the convenience of a Python wrapper. This enables Skema to act as an IL Client that loads and drives any of the OpenMAX IL components accessible to the IL Core.

## How to install Skema
For now, the recommended way to try Tizonia and Skema is use the [download tool](http://tizonia.org/download/index.html).

## How to run Skema
The following sections explain the typical workflow 

### Set the LD_LIBRARY_PATH variable

Skema needs to load the Tizonia OpenMAX IL core dynamic library. If Tizonia was
installed in a non-standard location, then before you run skema make sure you
set the `LD_LIBRARY_PATH` environment variable to point to the `lib` directory
where the IL Core library is located. E.g.:

```
[juanrubio@gobo] [15:02] [~/work/skema/bin]: export LD_LIBRARY_PATH=/home/juanrubio/temp/lib
```

### Available Skema commands

Run `skema help` for the available commands:

```
[juanrubio@gobo] [15:02] [~/work/skema/bin]: ./skema help

Available commands:

  list_installed_suites
  list_installed_tags
  help
  list_suites
  uninstall_tag
  version
  install_suite
  run_suite
  list_tags
  uninstall_suite
  install_tag

To access extended help on a command use 'skema help [command]'
```

### List all available XML tags and Skema suites

Firstly, you will need to install all the available tags and suites found under Skema's source tree. The available suites and tags can be listed like this:

```
[juanrubio@gobo] [15:02] [~/work/skema/bin]: ./skema list_tags
OMX_BaseProfileAllocateBuffers
OMX_BaseProfileFreeBuffers
OMX_BaseProfilePort
OMX_BaseProfileStartBufferExchange
OMX_ComponentNameEnum
OMX_ComponentOfRoleEnum
OMX_Deinit
OMX_ExpectEvent
OMX_FreeHandle
OMX_GetComponentVersion
OMX_GetContentURI
OMX_GetHandle
OMX_GetParameter
OMX_Init
OMX_RoleOfComponentEnum
OMX_SendCommand
OMX_SetComponentRole
OMX_SetContentURI
OMX_SetParameter
OMX_SetupTunnel
OMX_TeardownTunnel
OMX_Wait

[juanrubio@gobo] [15:02] [~/work/skema/bin]: ./skema list_suites
PcmPlayback
PcmPlaybackBaseProfile
Mp3Playback
Vp8Playback
ComponentNameEnum
ComponentOfRoleEnum
RoleOfComponentEnum
StateMachine
```

### Install all available tags and suites

As a prerequisite, you need to install both tags and suites. To install a tag
or suite, simply use the corresponding command. For example:

```
[juanrubio@gobo] [15:02] [~/work/skema/bin]: ./skema install_tag OMX_ComponentNameEnum
...

[juanrubio@gobo] [15:02] [~/work/skema/bin]: ./skema install_suite ComponentNameEnum
...

```

### Run a suite

This is the description of the *run_suite* command

```
[juanrubio@gobo] [15:02] [~/work/skema/bin]: ./skema help run_suite
Usage: skema run_suite SUITENAME

Options:
  -h, --help            show this help message and exit
  -q, --quiet           
  -o DIR, --output=DIR  Store processed suite output to DIR

Description:
Run suites
```

Once all the tags and suites have been installed, you can run any of the
installed suites for example like this:


```
[juanrubio@gobo] [15:02] [~/work/skema/bin]: ./skema run_suite Mp3Playback --quiet

```

### Suite execution results

If you didn't use the `-o` flag, Skema output logs will be placed in a
directory under `$HOME/.local/share/skema/results/`

An example of Skema log file can be found [here](Skema log files)


### Known issues

While running skema suites under Ubuntu 12.04 (Python 2.7.3), the Python
interpreter sometimes segfaults during the cleanup phase, something like this:

```
     Program received signal SIGSEGV, Segmentation fault.
     0x0000000000568af8 in visit_decref ()
     (gdb) bt
     #0  0x0000000000568af8 in visit_decref ()
     #1  0x0000000000567376 in dict_traverse.18311 ()
     #2  0x0000000000543015 in collect.48496 ()
     #3  0x00000000004aedf0 in Py_Finalize ()
     #4  0x00000000004af358 in Py_Exit ()
     #5  0x00000000004af42a in handle_system_exit.42667 ()
     #6  0x00000000004a93fa in PyRun_SimpleFileExFlags ()
     #7  0x00000000004aa8bd in Py_Main ()
     #8  0x00007ffff68df76d in __libc_start_main (main=0x41b980 <main>, argc=4, ubp_av=0x7fffffffe278, init=<optimised out>, fini=<optimised out>, rtld_fini=<optimised out>, stack_end=0x7fffffffe268)
         at libc-start.c:226
     #9  0x000000000041b9b1 in _start ()
```

There seems to be a bug open in Launchpad that refers to this issue (see
[python2.7 crashed with SIGSEGV in visit_decref()](https://bugs.launchpad.net/ubuntu/+source/python2.7/+bug/1061968))

This seems to be an Ubuntu-specific issue as I can't reproduce it in other
Linux distros like Linux Mint 14.
