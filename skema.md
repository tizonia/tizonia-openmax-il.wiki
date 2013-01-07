## Skema test execution framework - An introduction

With Skema, you can create tests suites using an XML syntax like [this](Mp3Playback01). 

Skema parses the so-called **suites**. These are XML files that have associated a python script of the same name.  For example, in order to define a new suite, e.g. **Mp3Playback**, you need to produce a  `Mp3Playback.xml` and a `Mp3Playback.py` files.

Skema suites are located under the [skema/skema/suites](https://github.com/tizonia/skema/tree/master/skema/suites) folder in Skema's repository. Whenever an XML suite is loaded and parsed by Skema, it executes each of the XML tags found in the file. 

The execution of the XML tags is possible because each tag is associated to a Python module of the same name. Skema XML tags are located under the [skema/skema/tags](https://github.com/tizonia/skema/tree/master/skema/tags) folder in Skema's repository. An example of Skema XML tag is **OMX_SendCommand**. This tag is defined in [OMX_SendCommand.py](https://github.com/tizonia/skema/blob/master/skema/tags/OMX_SendCommand.py). Whenever the `OMX_SendCommand` XML tag is parsed, the corresponding `OMX_SendCommand.py` Python module is loaded and executed. These `tag` modules are written making use of the [Ctypes](http://docs.python.org/2/library/ctypes.html)-based [omxil12.py](https://github.com/tizonia/skema/blob/master/skema/omxil12.py) library, which is used in Skema to load and use the IL Core dynamic library using Python. This allows Skema's Python code to load and drive any OpenMAX IL component visible to the IL Core.

## How to run Skema

### Available Skema commands

Run `skema help` for the available commands:

```
[joni@gobo] [15:02] [~/work/skema/bin]: ./skema help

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
[joni@gobo] [15:02] [~/work/skema/bin]: ./skema list_tags
OMX_ComponentNameEnum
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
OMX_SetContentURI
OMX_SetParameter
OMX_SetupTunnel

[joni@gobo] [15:02] [~/work/skema/bin]: ./skema list_suites
ComponentNameEnum
RoleOfComponentEnum
PcmPlayback
Mp3Playback
Vp8Playback
```

### Install all available tags suites

To install a tag or suite, simply use the corresponding command. For example:

```
[joni@gobo] [15:02] [~/work/skema/bin]: ./skema install_tag OMX_ComponentNameEnum
...

[joni@gobo] [15:02] [~/work/skema/bin]: ./skema install_suite compnames
...

```


### Run a suite

Once the tags and suites have been installed, you can run one of the installed suites like this:


```
[joni@gobo] [15:02] [~/work/skema/bin]: ./skema run_suite Mp3Playback --quiet

```

### Suite execution results

After the suite execution is complete, Skema output logs can be found in a directory under `$HOME/.local/share/skema/results/`.

An example of Skema log file can be found [here](Skema log files)

