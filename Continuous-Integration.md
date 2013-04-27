**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Continuous Integration]]** | **[[Acknowledgements]]**

Continuous Integration
------------------------

## Travis CI
There are hooks setup in the 'tizonia-openmax-il' repo for the travis-ci.org continuous integration service.
- [![Build Status](https://travis-ci.org/tizonia/tizonia-openmax-il.png)](https://travis-ci.org/tizonia/tizonia-openmax-il)
- travis-ci.org uses 32-bit Ubuntu Linux 12.04 (server edition).
- Currently the project is only built in travis. No tests are run due to travis-ci recommendation of limiting runs to 10-15 min.

## Buildbot
There is also a Buildbot instance that runs automated unit tests plus a number of other things (skema suites).
- At the moment the Buildbot instance is not publicly
accessible, so this is just an export of the 'unit-tests' builder running on a 
checkout of the most recent version of the repo.
- The buildbot runs on Ubuntu Linux 12.04 (server edition) 3.2.0-40-generic #64-Ubuntu SMP x86_64 GNU/Linux

## Build Info
- Builder name : unit-tests
- Build number : 622
- Build reason : The Nightly scheduler named 'unit-tests-nightly' triggered this build
{  u'branch': u'default'}

## Remarks

	successful


## Build Steps



### hg : update

- Mercurial branch : default
- Got revision : 3c2e878d1e47375c2d5e3ea435325d2f6d5057ee
- started : 	[true]
- finished : 	[true] 
- Log file : 	[hg](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/hg.zip?raw=true)


### shell : '/var/lib/buildbot/slaves/tizonia-slave/buildtizonia

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell.zip?raw=true)


### shell_1 : '/var/lib/buildbot/slaves/tizonia-slave/ut_libtizosal.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_1](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_1.zip?raw=true)


### shell_2 : '/var/lib/buildbot/slaves/tizonia-slave/ut_rm.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_2](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_2.zip?raw=true)


### shell_3 : '/var/lib/buildbot/slaves/tizonia-slave/ut_libtizcore.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_3](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_3.zip?raw=true)


### shell_4 : '/var/lib/buildbot/slaves/tizonia-slave/ut_libtizonia.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_4](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_4.zip?raw=true)


### shell_5 : '/var/lib/buildbot/slaves/tizonia-slave/ut_audio_renderer.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_5](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_5.zip?raw=true)


### shell_6 : '/var/lib/buildbot/slaves/tizonia-slave/ut_file_reader.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_6](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_6.zip?raw=true)


### shell_7 : '/var/lib/buildbot/slaves/tizonia-slave/ut_file_writer.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_7](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_7.zip?raw=true)


### shell_8 : '/var/lib/buildbot/slaves/tizonia-slave/ut_mp3_decoder.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_8](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_8.zip?raw=true)


### shell_9 : '/var/lib/buildbot/slaves/tizonia-slave/ut_mp3_encoder.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_9](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_9.zip?raw=true)


### shell_10 : '/var/lib/buildbot/slaves/tizonia-slave/ut_vp8_decoder.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_10](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_10.zip?raw=true)


### shell_11 : '/var/lib/buildbot/slaves/tizonia-slave/ut_yuv_renderer.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_11](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_11.zip?raw=true)


### shell_12 : '/var/lib/buildbot/slaves/tizonia-slave/ut_http_renderer.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_12](https://github.com/juanrubio/tizonia-buildbot-logs/blob/master/shell_12.zip?raw=true)
