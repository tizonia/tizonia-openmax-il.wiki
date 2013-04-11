**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Continuous Integration]]** | **[[Acknowledgements]]**

Continuous Integration
------------------------

## Travis CI
There are hooks setup in the 'tizonia-openmax-il' repo for the travis-ci.org continuous integration service.
- The project page is : https://travis-ci.org/tizonia/tizonia-openmax-il/
- travis-ci.org uses 32-bit Ubuntu Linux 12.04 (server edition).
- Currently the project is only built is in travis. No tests are run due to travis-ci recommendation of limiting runs to 10-15 min.

## Buildbot
--------

There is also a Buildbot instance that runs automated unit tests plus a number of other things (skema suites).
- At the moment the Buildbot instance is not publicly
accessible, so this is just an export of the 'unit-tests' builder running on a 
checkout of the most recent version of the repo.
- The buildbot runs on Ubuntu Linux 12.04 (server edition) 3.2.0-40-generic #64-Ubuntu SMP x86_64 GNU/Linux

## Build Info
- Builder name : unit-tests
- Build number : 569
- Build reason : scheduler
{  u'branch': u'default',
   u'changes': [  {  u'at': u'Thu 11 Apr 2013 00:51:52',
                     u'branch': u'default',
                     u'comments': u'Updated README.md',
                     u'files': [{  u'name': u'README.md'}],
                     u'number': 203,
                     u'project': u"'Tizonia OpenMAX IL'",
                     u'repository': u'work/tizonia',
                     u'rev': u'cb0d2ba98a52a38d74eaea372ab6a169337866bb',
                     u'revision': u'cb0d2ba98a52a38d74eaea372ab6a169337866bb',
                     u'when': 1365637912,
                     u'who': u'Juan A. Rubio <jarubio2001@gmail.com>'},
                  {  u'at': u'Thu 11 Apr 2013 00:51:52',
                     u'branch': u'default',
                     u'comments': u'Trying to fix README.md bulleted lists',
                     u'files': [{  u'name': u'README.md'}],
                     u'number': 204,
                     u'project': u"'Tizonia OpenMAX IL'",
                     u'repository': u'work/tizonia',
                     u'rev': u'ed628c01264e98d397440adf9bf961c04f24e288',
                     u'revision': u'ed628c01264e98d397440adf9bf961c04f24e288',
                     u'when': 1365637912,
                     u'who': u'Juan A. Rubio <jarubio2001@gmail.com>'},
                  {  u'at': u'Thu 11 Apr 2013 00:51:52',
                     u'branch': u'default',
                     u'comments': u'Updated README.md',
                     u'files': [{  u'name': u'README.md'}],
                     u'number': 205,
                     u'project': u"'Tizonia OpenMAX IL'",
                     u'repository': u'work/tizonia',
                     u'rev': u'4270c9997923601742efd6b9d717c0275663e940',
                     u'revision': u'4270c9997923601742efd6b9d717c0275663e940',
                     u'when': 1365637912,
                     u'who': u'Juan A. Rubio <jarubio2001@gmail.com>'},
                  {  u'at': u'Thu 11 Apr 2013 00:51:52',
                     u'branch': u'default',
                     u'comments': u'Configuration and scripts for travis-ci',
                     u'files': [  {  u'name': u'.travis.yml'},
                                  {  u'name': u'tools/buildtizonia'}],
                     u'number': 206,
                     u'project': u"'Tizonia OpenMAX IL'",
                     u'repository': u'work/tizonia',
                     u'rev': u'5d0a30db7e7a602dbdbe1f4ea60ae63e231199f9',
                     u'revision': u'5d0a30db7e7a602dbdbe1f4ea60ae63e231199f9',
                     u'when': 1365637912,
                     u'who': u'Juan A. Rubio <jarubio2001@gmail.com>'},
                  {  u'at': u'Thu 11 Apr 2013 00:51:52',
                     u'branch': u'default',
                     u'comments': u'Fixes in the travis configuration',
                     u'files': [  {  u'name': u'.travis.yml'},
                                  {  u'name': u'tools/buildtizonia'}],
                     u'number': 207,
                     u'project': u"'Tizonia OpenMAX IL'",
                     u'repository': u'work/tizonia',
                     u'rev': u'351410a38239f293c047d89483d840768336f666',
                     u'revision': u'351410a38239f293c047d89483d840768336f666',
                     u'when': 1365637912,
                     u'who': u'Juan A. Rubio <jarubio2001@gmail.com>'},
                  {  u'at': u'Thu 11 Apr 2013 00:51:52',
                     u'branch': u'default',
                     u'comments': u'Some more fixes in the travis-ci configuration',
                     u'files': [  {  u'name': u'.travis.yml'},
                                  {  u'name': u'tools/buildtizonia'}],
                     u'number': 208,
                     u'project': u"'Tizonia OpenMAX IL'",
                     u'repository': u'work/tizonia',
                     u'rev': u'7d2bf12d8a634507d69ac48c758fdfae57e75c25',
                     u'revision': u'7d2bf12d8a634507d69ac48c758fdfae57e75c25',
                     u'when': 1365637912,
                     u'who': u'Juan A. Rubio <jarubio2001@gmail.com>'},
                  {  u'at': u'Thu 11 Apr 2013 00:51:52',
                     u'branch': u'default',
                     u'comments': u'Renamed tizscheduler apis from tiz_ to tiz_comp\nAdded thread names.',
                     u'files': [  {  u'name': u'libtizcore/src/tizcore.c'},
                                  {  u'name': u'libtizonia/src/tizkernel.c'},
                                  {  u'name': u'libtizonia/src/tizport.c'},
                                  {  u'name': u'libtizonia/src/tizport.h'},
                                  {  u'name': u'libtizonia/src/tizport_decls.h'},
                                  {  u'name': u'libtizonia/src/tizscheduler.c'},
                                  {  u'name': u'libtizonia/src/tizscheduler.h'},
                                  {  u'name': u'libtizonia/src/tizservant.c'},
                                  {  u'name': u'libtizonia/src/tizservant.h'},
                                  {  u'name': u'libtizonia/src/tizservant_decls.h'},
                                  {  u'name': u'libtizonia/test_component/tiztc.c'},
                                  {  u'name': u'libtizosal/src/tizosalev.c'},
                                  {  u'name': u'libtizosal/src/tizosalthread.c'},
                                  {  u'name': u'libtizosal/src/tizosalthread.h'},
                                  {  u'name': u'rm/libtizrmproxy/src/tizrmproxy_c.cc'},
                                  {  u'name': u'tizcomps/audio_renderer/src/ar.c'},
                                  {  u'name': u'tizcomps/file_reader/src/fr.c'},
                                  {  u'name': u'tizcomps/file_writer/src/fw.c'},
                                  {  u'name': u'tizcomps/http_renderer/src/icer.c'},
                                  {  u'name': u'tizcomps/http_renderer/src/icercon.c'},
                                  {  u'name': u'tizcomps/mp3_decoder/src/mp3d.c'},
                                  {  u'name': u'tizcomps/mp3_encoder/src/mp3e.c'},
                                  {  u'name': u'tizcomps/templates/filter/src/fr.c'},
                                  {  u'name': u'tizcomps/templates/source/src/fr.c'},
                                  {  u'name': u'tizcomps/vp8_decoder/src/vp8d.c'},
                                  {  u'name': u'tizcomps/vp8_encoder/src/vp8e.c'},
                                  {  u'name': u'tizcomps/webp_decoder/src/webpd.c'},
                                  {  u'name': u'tizcomps/webp_encoder/src/webpe.c'},
                                  {  u'name': u'tizcomps/yuv_renderer/src/sdlivr.c'}],
                     u'number': 209,
                     u'project': u"'Tizonia OpenMAX IL'",
                     u'repository': u'work/tizonia',
                     u'rev': u'553337cfd537240cf16df32130b9ad3a941e1c33',
                     u'revision': u'553337cfd537240cf16df32130b9ad3a941e1c33',
                     u'when': 1365637912,
                     u'who': u'Juan A. Rubio <jarubio2001@gmail.com>'}],
   u'project': u"'Tizonia OpenMAX IL'",
   u'repository': u'work/tizonia',
   u'revision': u'553337cfd537240cf16df32130b9ad3a941e1c33'}

## Remarks

	successful


## Build Steps



### hg : update

- Mercurial branch : default
- Got revision : 553337cfd537240cf16df32130b9ad3a941e1c33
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
