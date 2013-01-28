**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Buildbot]]** | **[[Acknowledgements]]**

Buildbot Results
----------------

There is a Buildbot instance that runs automated unit tests plus a number of
other tests suites. At the moment the Buildbot instance is not publicly
accessible, so this is just an export of 'unit-tests' builder running on a 
checkout of the most recent version of the repo.

## Build Info
- Builder name : unit-tests
- Build number : 364
- Build reason : scheduler
{  u'branch': u'default',
   u'changes': [  {  u'at': u'Mon 28 Jan 2013 03:26:41',
                     u'branch': u'default',
                     u'comments': u'Use tiz_state_to_str () instead of tiz_fsm_state_to_str () in unit tests',
                     u'files': [  {  u'name': u'tizcomps/audio_renderer/tests/check_audio_renderer.c'},
                                  {  u'name': u'tizcomps/file_reader/tests/check_file_reader.c'},
                                  {  u'name': u'tizcomps/mp3_decoder/tests/check_mp3_decoder.c'},
                                  {  u'name': u'tizcomps/vp8_decoder/tests/check_vp8_decoder.c'},
                                  {  u'name': u'tizcomps/yuv_renderer/tests/check_yuv_renderer.c'}],
                     u'number': 91,
                     u'project': u"'Tizonia OpenMAX IL'",
                     u'repository': u'work/tizonia',
                     u'rev': u'ea4c66098370c3cb59312023f083839948eadd4b',
                     u'revision': u'ea4c66098370c3cb59312023f083839948eadd4b',
                     u'when': 1359343601,
                     u'who': u'Juan A. Rubio <juan.rubio@aratelia.com>'}],
   u'project': u"'Tizonia OpenMAX IL'",
   u'repository': u'work/tizonia',
   u'revision': u'ea4c66098370c3cb59312023f083839948eadd4b'}

## Remarks

	successful


## Build Steps



### hg : update

- Mercurial branch : default
- Got revision : ea4c66098370c3cb59312023f083839948eadd4b
- started : 	[true]
- finished : 	[true] 
- Log file : 	[hg]


### shell : '/var/lib/buildbot/slaves/tizonia-slave/buildtizonia

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell]


### shell_1 : '/var/lib/buildbot/slaves/tizonia-slave/ut_libtizosal.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_1]


### shell_2 : '/var/lib/buildbot/slaves/tizonia-slave/ut_rm.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_2]


### shell_3 : '/var/lib/buildbot/slaves/tizonia-slave/ut_libtizcore.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_3]


### shell_4 : '/var/lib/buildbot/slaves/tizonia-slave/ut_libtizonia.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_4]


### shell_5 : '/var/lib/buildbot/slaves/tizonia-slave/ut_audio_renderer.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_5]


### shell_6 : '/var/lib/buildbot/slaves/tizonia-slave/ut_file_reader.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_6]


### shell_7 : '/var/lib/buildbot/slaves/tizonia-slave/ut_mp3_decoder.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_7]


### shell_8 : '/var/lib/buildbot/slaves/tizonia-slave/ut_vp8_decoder.sh'

- started : 	[true]
- finished : 	[true] 
- Log file : 	[shell_8]
