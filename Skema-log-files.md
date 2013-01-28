**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Buildbot]]** | **[[Acknowledgements]]**

## Example log file

This is the output produced by Skema after running the `mp3playback` XML suite.
```
2013-01-05 19:58:44,406 - INFO : log
2013-01-05 19:58:44,408 - INFO : [Use Case : Mp3Playback01]
2013-01-05 19:58:44,417 - INFO : 
2013-01-05 19:58:44,417 - INFO : 
2013-01-05 19:58:44,417 - INFO : 
2013-01-05 19:58:44,417 - INFO : 
2013-01-05 19:58:44,417 - INFO : [OMX_Init '/home/juanrubio/temp/lib/libtizcore.so']
2013-01-05 19:58:44,429 - INFO : 
2013-01-05 19:58:44,429 - INFO : [OMX_Init -> 'OMX_ErrorNone']
2013-01-05 19:58:44,437 - INFO : 
2013-01-05 19:58:44,437 - INFO : 
2013-01-05 19:58:44,437 - INFO : 
2013-01-05 19:58:44,437 - INFO : 
2013-01-05 19:58:44,437 - INFO : [OMX_GetHandle 'OMX.Aratelia.file_reader.binary']
2013-01-05 19:58:44,438 - INFO : 
2013-01-05 19:58:44,438 - INFO : [OMX_GetHandle -> 'OMX_ErrorNone']
2013-01-05 19:58:44,445 - INFO : 
2013-01-05 19:58:44,445 - INFO : 
2013-01-05 19:58:44,445 - INFO : 
2013-01-05 19:58:44,445 - INFO : 
2013-01-05 19:58:44,445 - INFO : [OMX_GetHandle 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 19:58:44,446 - INFO : 
2013-01-05 19:58:44,447 - INFO : [OMX_GetHandle -> 'OMX_ErrorNone']
2013-01-05 19:58:44,454 - INFO : 
2013-01-05 19:58:44,454 - INFO : 
2013-01-05 19:58:44,454 - INFO : 
2013-01-05 19:58:44,454 - INFO : 
2013-01-05 19:58:44,454 - INFO : [OMX_GetHandle 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 19:58:44,455 - INFO : 
2013-01-05 19:58:44,455 - INFO : [OMX_GetHandle -> 'OMX_ErrorNone']
2013-01-05 19:58:44,462 - INFO : 
2013-01-05 19:58:44,463 - INFO : 
2013-01-05 19:58:44,463 - INFO : 
2013-01-05 19:58:44,463 - INFO : 
2013-01-05 19:58:44,463 - INFO : [OMX_GetComponentVersion 'OMX.Aratelia.file_reader.binary']
2013-01-05 19:58:44,463 - INFO : 
2013-01-05 19:58:44,463 - INFO : 	[Component Version]
2013-01-05 19:58:44,463 - INFO : 		[nVersionMajor -> '244']
2013-01-05 19:58:44,463 - INFO : 		[nVersionMinor -> '241']
2013-01-05 19:58:44,463 - INFO : 		[nRevision -> '79']
2013-01-05 19:58:44,463 - INFO : 		[nStep -> '182']
2013-01-05 19:58:44,463 - INFO : 
2013-01-05 19:58:44,463 - INFO : 	[Spec Version]
2013-01-05 19:58:44,463 - INFO : 		[nVersionMajor -> '1']
2013-01-05 19:58:44,464 - INFO : 		[nVersionMinor -> '2']
2013-01-05 19:58:44,464 - INFO : 		[nRevision -> '0']
2013-01-05 19:58:44,464 - INFO : 		[nStep -> '0']
2013-01-05 19:58:44,464 - INFO : 
2013-01-05 19:58:44,464 - INFO : [OMX_GetComponentVersion -> 'OMX_ErrorNone']
2013-01-05 19:58:44,471 - INFO : 
2013-01-05 19:58:44,471 - INFO : 
2013-01-05 19:58:44,471 - INFO : 
2013-01-05 19:58:44,471 - INFO : 
2013-01-05 19:58:44,471 - INFO : [OMX_GetComponentVersion 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 19:58:44,471 - INFO : 
2013-01-05 19:58:44,471 - INFO : 	[Component Version]
2013-01-05 19:58:44,471 - INFO : 		[nVersionMajor -> '1']
2013-01-05 19:58:44,471 - INFO : 		[nVersionMinor -> '0']
2013-01-05 19:58:44,471 - INFO : 		[nRevision -> '0']
2013-01-05 19:58:44,471 - INFO : 		[nStep -> '0']
2013-01-05 19:58:44,471 - INFO : 
2013-01-05 19:58:44,471 - INFO : 	[Spec Version]
2013-01-05 19:58:44,471 - INFO : 		[nVersionMajor -> '1']
2013-01-05 19:58:44,472 - INFO : 		[nVersionMinor -> '2']
2013-01-05 19:58:44,472 - INFO : 		[nRevision -> '0']
2013-01-05 19:58:44,472 - INFO : 		[nStep -> '0']
2013-01-05 19:58:44,472 - INFO : 
2013-01-05 19:58:44,472 - INFO : [OMX_GetComponentVersion -> 'OMX_ErrorNone']
2013-01-05 19:58:44,479 - INFO : 
2013-01-05 19:58:44,479 - INFO : 
2013-01-05 19:58:44,479 - INFO : 
2013-01-05 19:58:44,479 - INFO : 
2013-01-05 19:58:44,479 - INFO : [OMX_GetComponentVersion 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 19:58:44,479 - INFO : 
2013-01-05 19:58:44,479 - INFO : 	[Component Version]
2013-01-05 19:58:44,479 - INFO : 		[nVersionMajor -> '1']
2013-01-05 19:58:44,480 - INFO : 		[nVersionMinor -> '0']
2013-01-05 19:58:44,480 - INFO : 		[nRevision -> '0']
2013-01-05 19:58:44,480 - INFO : 		[nStep -> '0']
2013-01-05 19:58:44,480 - INFO : 
2013-01-05 19:58:44,480 - INFO : 	[Spec Version]
2013-01-05 19:58:44,480 - INFO : 		[nVersionMajor -> '1']
2013-01-05 19:58:44,480 - INFO : 		[nVersionMinor -> '2']
2013-01-05 19:58:44,480 - INFO : 		[nRevision -> '0']
2013-01-05 19:58:44,480 - INFO : 		[nStep -> '0']
2013-01-05 19:58:44,480 - INFO : 
2013-01-05 19:58:44,480 - INFO : [OMX_GetComponentVersion -> 'OMX_ErrorNone']
2013-01-05 19:58:44,487 - INFO : 
2013-01-05 19:58:44,487 - INFO : 
2013-01-05 19:58:44,487 - INFO : 
2013-01-05 19:58:44,487 - INFO : 
2013-01-05 19:58:44,487 - INFO : [OMX_GetParameter 'OMX_IndexParamPortDefinition' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-01-05 19:58:44,488 - INFO : 
2013-01-05 19:58:44,488 - INFO : 	[struct_OMX_PARAM_PORTDEFINITIONTYPE]
2013-01-05 19:58:44,488 - INFO : 	[nSize -> '92']
2013-01-05 19:58:44,488 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,488 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,488 - INFO : 	[eDir -> 'OMX_DirInput']
2013-01-05 19:58:44,488 - INFO : 	[nBufferCountActual -> '2']
2013-01-05 19:58:44,489 - INFO : 	[nBufferCountMin -> '2']
2013-01-05 19:58:44,489 - INFO : 	[nBufferSize -> '1024']
2013-01-05 19:58:44,489 - INFO : 	[bEnabled -> '1']
2013-01-05 19:58:44,489 - INFO : 	[bPopulated -> '0']
2013-01-05 19:58:44,489 - INFO : 	[eDomain -> 'OMX_PortDomainAudio']
2013-01-05 19:58:44,489 - INFO : 	[struct_OMX_AUDIO_PORTDEFINITIONTYPE]
2013-01-05 19:58:44,489 - INFO : 		[pNativeRender -> 'None']
2013-01-05 19:58:44,489 - INFO : 		[bFlagErrorConcealment -> '0']
2013-01-05 19:58:44,489 - INFO : 		[eEncoding -> 'OMX_AUDIO_CodingPCM']
2013-01-05 19:58:44,489 - INFO : 	[bBuffersContiguous -> '0']
2013-01-05 19:58:44,489 - INFO : 	[nBufferAlignment -> '0']
2013-01-05 19:58:44,489 - INFO : 
2013-01-05 19:58:44,489 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,497 - INFO : 
2013-01-05 19:58:44,498 - INFO : 
2013-01-05 19:58:44,498 - INFO : 
2013-01-05 19:58:44,498 - INFO : 
2013-01-05 19:58:44,498 - INFO : [OMX_SetParameter 'OMX_IndexParamPortDefinition' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-01-05 19:58:44,499 - INFO : 
2013-01-05 19:58:44,499 - INFO : 	[struct_OMX_PARAM_PORTDEFINITIONTYPE]
2013-01-05 19:58:44,499 - INFO : 	[nSize -> '92']
2013-01-05 19:58:44,499 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,499 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,499 - INFO : 	[eDir -> 'OMX_DirInput']
2013-01-05 19:58:44,499 - INFO : 	[nBufferCountActual -> '4']
2013-01-05 19:58:44,499 - INFO : 	[nBufferCountMin -> '2']
2013-01-05 19:58:44,499 - INFO : 	[nBufferSize -> '1024']
2013-01-05 19:58:44,499 - INFO : 	[bEnabled -> '1']
2013-01-05 19:58:44,500 - INFO : 	[bPopulated -> '0']
2013-01-05 19:58:44,500 - INFO : 	[eDomain -> 'OMX_PortDomainAudio']
2013-01-05 19:58:44,500 - INFO : 		[struct_OMX_AUDIO_PORTDEFINITIONTYPE]
2013-01-05 19:58:44,500 - INFO : 		[pNativeRender -> 'None']
2013-01-05 19:58:44,500 - INFO : 		[bFlagErrorConcealment -> '0']
2013-01-05 19:58:44,500 - INFO : 		[eEncoding -> 'OMX_AUDIO_CodingPCM']
2013-01-05 19:58:44,500 - INFO : 	[bBuffersContiguous -> '0']
2013-01-05 19:58:44,500 - INFO : 	[nBufferAlignment -> '0']
2013-01-05 19:58:44,500 - INFO : 
2013-01-05 19:58:44,500 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,510 - INFO : 
2013-01-05 19:58:44,510 - INFO : 
2013-01-05 19:58:44,510 - INFO : 
2013-01-05 19:58:44,510 - INFO : 
2013-01-05 19:58:44,510 - INFO : [OMX_GetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-01-05 19:58:44,510 - INFO : 
2013-01-05 19:58:44,510 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-01-05 19:58:44,510 - INFO : 	[nSize -> '16']
2013-01-05 19:58:44,511 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,511 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,511 - INFO : 	[eBufferSupplier -> '1']
2013-01-05 19:58:44,511 - INFO : 
2013-01-05 19:58:44,511 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,519 - INFO : 
2013-01-05 19:58:44,519 - INFO : 
2013-01-05 19:58:44,519 - INFO : 
2013-01-05 19:58:44,519 - INFO : 
2013-01-05 19:58:44,519 - INFO : [OMX_SetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-01-05 19:58:44,519 - INFO : 
2013-01-05 19:58:44,519 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-01-05 19:58:44,519 - INFO : 	[nSize -> '16']
2013-01-05 19:58:44,519 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,519 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,520 - INFO : 	[eBufferSupplier -> '2']
2013-01-05 19:58:44,520 - INFO : 
2013-01-05 19:58:44,520 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,527 - INFO : 
2013-01-05 19:58:44,527 - INFO : 
2013-01-05 19:58:44,528 - INFO : 
2013-01-05 19:58:44,528 - INFO : 
2013-01-05 19:58:44,528 - INFO : [OMX_GetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_decoder.mp3:Port-0']
2013-01-05 19:58:44,528 - INFO : 
2013-01-05 19:58:44,528 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-01-05 19:58:44,528 - INFO : 	[nSize -> '16']
2013-01-05 19:58:44,528 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,528 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,528 - INFO : 	[eBufferSupplier -> '1']
2013-01-05 19:58:44,528 - INFO : 
2013-01-05 19:58:44,528 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,536 - INFO : 
2013-01-05 19:58:44,536 - INFO : 
2013-01-05 19:58:44,536 - INFO : 
2013-01-05 19:58:44,536 - INFO : 
2013-01-05 19:58:44,536 - INFO : [OMX_SetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_decoder.mp3:Port-0']
2013-01-05 19:58:44,537 - INFO : 
2013-01-05 19:58:44,537 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-01-05 19:58:44,537 - INFO : 	[nSize -> '16']
2013-01-05 19:58:44,537 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,537 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,537 - INFO : 	[eBufferSupplier -> '2']
2013-01-05 19:58:44,537 - INFO : 
2013-01-05 19:58:44,537 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,544 - INFO : 
2013-01-05 19:58:44,544 - INFO : 
2013-01-05 19:58:44,544 - INFO : 
2013-01-05 19:58:44,544 - INFO : 
2013-01-05 19:58:44,544 - INFO : [OMX_GetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_decoder.mp3:Port-1']
2013-01-05 19:58:44,545 - INFO : 
2013-01-05 19:58:44,545 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-01-05 19:58:44,545 - INFO : 	[nSize -> '16']
2013-01-05 19:58:44,545 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,545 - INFO : 	[nPortIndex -> '1']
2013-01-05 19:58:44,545 - INFO : 	[eBufferSupplier -> '1']
2013-01-05 19:58:44,545 - INFO : 
2013-01-05 19:58:44,545 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,552 - INFO : 
2013-01-05 19:58:44,552 - INFO : 
2013-01-05 19:58:44,552 - INFO : 
2013-01-05 19:58:44,552 - INFO : 
2013-01-05 19:58:44,552 - INFO : [OMX_SetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_decoder.mp3:Port-1']
2013-01-05 19:58:44,553 - INFO : 
2013-01-05 19:58:44,553 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-01-05 19:58:44,553 - INFO : 	[nSize -> '16']
2013-01-05 19:58:44,553 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,553 - INFO : 	[nPortIndex -> '1']
2013-01-05 19:58:44,553 - INFO : 	[eBufferSupplier -> '2']
2013-01-05 19:58:44,553 - INFO : 
2013-01-05 19:58:44,553 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,560 - INFO : 
2013-01-05 19:58:44,560 - INFO : 
2013-01-05 19:58:44,560 - INFO : 
2013-01-05 19:58:44,560 - INFO : 
2013-01-05 19:58:44,560 - INFO : [OMX_GetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.file_reader.binary:Port-0']
2013-01-05 19:58:44,561 - INFO : 
2013-01-05 19:58:44,561 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-01-05 19:58:44,561 - INFO : 	[nSize -> '16']
2013-01-05 19:58:44,561 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,561 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,561 - INFO : 	[eBufferSupplier -> '1']
2013-01-05 19:58:44,561 - INFO : 
2013-01-05 19:58:44,561 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,568 - INFO : 
2013-01-05 19:58:44,569 - INFO : 
2013-01-05 19:58:44,569 - INFO : 
2013-01-05 19:58:44,569 - INFO : 
2013-01-05 19:58:44,569 - INFO : [OMX_SetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.file_reader.binary:Port-0']
2013-01-05 19:58:44,569 - INFO : 
2013-01-05 19:58:44,569 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-01-05 19:58:44,569 - INFO : 	[nSize -> '16']
2013-01-05 19:58:44,570 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,570 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,570 - INFO : 	[eBufferSupplier -> '2']
2013-01-05 19:58:44,570 - INFO : 
2013-01-05 19:58:44,570 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,577 - INFO : 
2013-01-05 19:58:44,577 - INFO : 
2013-01-05 19:58:44,577 - INFO : 
2013-01-05 19:58:44,577 - INFO : 
2013-01-05 19:58:44,577 - INFO : [OMX_GetParameter 'OMX_IndexParamAudioPcm' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-01-05 19:58:44,577 - INFO : 
2013-01-05 19:58:44,577 - INFO : 	[struct_OMX_AUDIO_PARAM_PCMMODETYPE]
2013-01-05 19:58:44,577 - INFO : 	[nSize -> '184']
2013-01-05 19:58:44,578 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,578 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,578 - INFO : 	[nChannels -> '2']
2013-01-05 19:58:44,578 - INFO : 	[eNumData -> '0']
2013-01-05 19:58:44,578 - INFO : 	[eEndian -> '1']
2013-01-05 19:58:44,578 - INFO : 	[bInterleaved -> '1']
2013-01-05 19:58:44,578 - INFO : 	[nBitPerSample -> '16']
2013-01-05 19:58:44,578 - INFO : 	[nSamplingRate -> '48000']
2013-01-05 19:58:44,578 - INFO : 	[ePCMMode -> '0']
2013-01-05 19:58:44,578 - INFO : 	[eChannelMapping -> '<skema.omxil12.c_long_Array_36 object at 0xb6c53bb4>']
2013-01-05 19:58:44,578 - INFO : 
2013-01-05 19:58:44,578 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,585 - INFO : 
2013-01-05 19:58:44,585 - INFO : 
2013-01-05 19:58:44,586 - INFO : 
2013-01-05 19:58:44,586 - INFO : 
2013-01-05 19:58:44,586 - INFO : [OMX_SetParameter 'OMX_IndexParamAudioPcm' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-01-05 19:58:44,586 - INFO : 
2013-01-05 19:58:44,586 - INFO : 	[struct_OMX_AUDIO_PARAM_PCMMODETYPE]
2013-01-05 19:58:44,586 - INFO : 	[nSize -> '184']
2013-01-05 19:58:44,586 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,587 - INFO : 	[nPortIndex -> '0']
2013-01-05 19:58:44,587 - INFO : 	[nChannels -> '2']
2013-01-05 19:58:44,587 - INFO : 	[eNumData -> '0']
2013-01-05 19:58:44,587 - INFO : 	[eEndian -> '0']
2013-01-05 19:58:44,587 - INFO : 	[bInterleaved -> '1']
2013-01-05 19:58:44,587 - INFO : 	[nBitPerSample -> '16']
2013-01-05 19:58:44,587 - INFO : 	[nSamplingRate -> '44100']
2013-01-05 19:58:44,587 - INFO : 	[ePCMMode -> '0']
2013-01-05 19:58:44,587 - INFO : 	[eChannelMapping -> '<skema.omxil12.c_long_Array_36 object at 0xb6c53bb4>']
2013-01-05 19:58:44,587 - INFO : 
2013-01-05 19:58:44,587 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-01-05 19:58:44,594 - INFO : 
2013-01-05 19:58:44,594 - INFO : 
2013-01-05 19:58:44,595 - INFO : 
2013-01-05 19:58:44,595 - INFO : 
2013-01-05 19:58:44,595 - INFO : [OMX_GetContentURI 'OMX_IndexParamContentURI' 'OMX.Aratelia.file_reader.binary:Port-0']
2013-01-05 19:58:44,595 - INFO : 
2013-01-05 19:58:44,595 - INFO : 	[struct_OMX_PARAM_CONTENTURITYPE]
2013-01-05 19:58:44,595 - INFO : 	[nSize -> '264']
2013-01-05 19:58:44,595 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,595 - INFO : 	[contentURI -> '/home/juanrubio/temp2/tizonia_test_media/pcm/Tom_Fahy_-_81_-_5sec_le_signed_16_44_1_stereo.raw']
2013-01-05 19:58:44,595 - INFO : 
2013-01-05 19:58:44,595 - INFO : [OMX_GetContentURI -> 'OMX_ErrorNone']
2013-01-05 19:58:44,602 - INFO : 
2013-01-05 19:58:44,602 - INFO : 
2013-01-05 19:58:44,602 - INFO : 
2013-01-05 19:58:44,602 - INFO : 
2013-01-05 19:58:44,602 - INFO : [OMX_SetContentURI 'OMX_IndexParamContentURI' 'OMX.Aratelia.file_reader.binary:Port-0' '/home/juanrubio/temp/tizonia_test_media/mp3/Emmas_Mini_-_Lost.mp3']
2013-01-05 19:58:44,603 - INFO : 
2013-01-05 19:58:44,603 - INFO : 	[struct_OMX_PARAM_CONTENTURITYPE]
2013-01-05 19:58:44,603 - INFO : 	[nSize -> '264']
2013-01-05 19:58:44,603 - INFO : 	[nVersion -> '00000201']
2013-01-05 19:58:44,603 - INFO : 	[contentURI -> '/home/juanrubio/temp/tizonia_test_media/mp3/Emmas_Mini_-_Lost.mp3']
2013-01-05 19:58:44,603 - INFO : 
2013-01-05 19:58:44,603 - INFO : [OMX_SetContentURI -> 'OMX_ErrorNone']
2013-01-05 19:58:44,611 - INFO : 
2013-01-05 19:58:44,611 - INFO : 
2013-01-05 19:58:44,611 - INFO : 
2013-01-05 19:58:44,611 - INFO : 
2013-01-05 19:58:44,611 - INFO : [OMX_SetupTunnel 'OMX.Aratelia.file_reader.binary:Port-0' <->  'OMX.Aratelia.audio_decoder.mp3:Port-0']
2013-01-05 19:58:44,612 - INFO : 
2013-01-05 19:58:44,612 - INFO : [OMX_SetupTunnel -> 'OMX_ErrorNone']
2013-01-05 19:58:44,620 - INFO : 
2013-01-05 19:58:44,620 - INFO : 
2013-01-05 19:58:44,620 - INFO : 
2013-01-05 19:58:44,620 - INFO : 
2013-01-05 19:58:44,620 - INFO : [OMX_SetupTunnel 'OMX.Aratelia.audio_decoder.mp3:Port-1' <->  'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-01-05 19:58:44,621 - INFO : 
2013-01-05 19:58:44,621 - INFO : [OMX_SetupTunnel -> 'OMX_ErrorNone']
2013-01-05 19:58:44,629 - INFO : 
2013-01-05 19:58:44,629 - INFO : 
2013-01-05 19:58:44,629 - INFO : 
2013-01-05 19:58:44,629 - INFO : 
2013-01-05 19:58:44,629 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-01-05 19:58:44,629 - INFO : 
2013-01-05 19:58:44,629 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' -> 'OMX_ErrorNone']
2013-01-05 19:58:44,637 - INFO : 
2013-01-05 19:58:44,637 - INFO : 
2013-01-05 19:58:44,637 - INFO : 
2013-01-05 19:58:44,637 - INFO : 
2013-01-05 19:58:44,637 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-01-05 19:58:44,637 - INFO : 
2013-01-05 19:58:44,637 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-01-05 19:58:44,644 - INFO : 
2013-01-05 19:58:44,644 - INFO : 
2013-01-05 19:58:44,644 - INFO : 
2013-01-05 19:58:44,644 - INFO : 
2013-01-05 19:58:44,644 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 19:58:44,645 - INFO : 
2013-01-05 19:58:44,645 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 19:58:45,293 - INFO : 
2013-01-05 19:58:45,293 - INFO : 
2013-01-05 19:58:45,293 - INFO : 
2013-01-05 19:58:45,293 - INFO : 
2013-01-05 19:58:45,293 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 19:58:45,293 - INFO : 
2013-01-05 19:58:45,294 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 19:58:45,310 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' has been received OK]
2013-01-05 19:58:45,328 - INFO : 
2013-01-05 19:58:45,329 - INFO : 
2013-01-05 19:58:45,329 - INFO : 
2013-01-05 19:58:45,329 - INFO : 
2013-01-05 19:58:45,329 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-01-05 19:58:45,329 - INFO : 
2013-01-05 19:58:45,329 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' -> 'OMX_ErrorNone']
2013-01-05 19:58:45,336 - INFO : 
2013-01-05 19:58:45,336 - INFO : 
2013-01-05 19:58:45,336 - INFO : 
2013-01-05 19:58:45,336 - INFO : 
2013-01-05 19:58:45,337 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 19:58:45,337 - INFO : 
2013-01-05 19:58:45,337 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 19:58:45,535 - INFO : 
2013-01-05 19:58:45,536 - INFO : 
2013-01-05 19:58:45,537 - INFO : 
2013-01-05 19:58:45,537 - INFO : 
2013-01-05 19:58:45,537 - INFO : 
2013-01-05 19:58:45,537 - INFO : 
2013-01-05 19:58:45,537 - INFO : 
2013-01-05 19:58:45,538 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 19:58:45,538 - INFO : 
2013-01-05 19:58:45,538 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 19:58:45,538 - INFO : 
2013-01-05 19:58:45,538 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-01-05 19:58:45,538 - INFO : 
2013-01-05 19:58:45,539 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 19:58:45,551 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' has been received OK]
2013-01-05 19:58:45,569 - INFO : 
2013-01-05 19:58:45,569 - INFO : 
2013-01-05 19:58:45,569 - INFO : 
2013-01-05 19:58:45,569 - INFO : 
2013-01-05 19:58:45,569 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 19:58:45,569 - INFO : 
2013-01-05 19:58:45,569 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' has already been received OK]
2013-01-05 19:58:45,576 - INFO : 
2013-01-05 19:58:45,576 - INFO : 
2013-01-05 19:58:45,576 - INFO : 
2013-01-05 19:58:45,576 - INFO : 
2013-01-05 19:58:45,576 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' 'OMX_CommandStateSet' 'OMX_StateExecuting' '0']
2013-01-05 19:58:45,577 - INFO : 
2013-01-05 19:58:45,577 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' -> 'OMX_ErrorNone']
2013-01-05 19:58:45,580 - INFO : 
2013-01-05 19:58:45,580 - INFO : 
2013-01-05 19:58:45,583 - INFO : 
2013-01-05 19:58:45,583 - INFO : 
2013-01-05 19:58:45,584 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 19:58:45,585 - INFO : 
2013-01-05 19:58:45,588 - INFO : 
2013-01-05 19:58:45,588 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-01-05 19:58:45,588 - INFO : 
2013-01-05 19:58:45,588 - INFO : 
2013-01-05 19:58:45,588 - INFO : 
2013-01-05 19:58:45,588 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-01-05 19:58:45,588 - INFO : 
2013-01-05 19:58:45,588 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' has already been received OK]
2013-01-05 19:58:45,596 - INFO : 
2013-01-05 19:58:45,596 - INFO : 
2013-01-05 19:58:45,596 - INFO : 
2013-01-05 19:58:45,596 - INFO : 
2013-01-05 19:58:45,596 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateExecuting' '0']
2013-01-05 19:58:45,597 - INFO : 
2013-01-05 19:58:45,597 - INFO : 
2013-01-05 19:58:45,597 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-01-05 19:58:45,597 - INFO : 
2013-01-05 19:58:45,598 - INFO : 
2013-01-05 19:58:45,598 - INFO : 
2013-01-05 19:58:45,600 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 19:58:45,601 - INFO : 
2013-01-05 19:58:45,602 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-01-05 19:58:45,606 - INFO : 
2013-01-05 19:58:45,606 - INFO : 
2013-01-05 19:58:45,606 - INFO : 
2013-01-05 19:58:45,606 - INFO : 
2013-01-05 19:58:45,606 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-01-05 19:58:45,607 - INFO : 
2013-01-05 19:58:45,607 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' has already been received OK]
2013-01-05 19:58:45,614 - INFO : 
2013-01-05 19:58:45,614 - INFO : 
2013-01-05 19:58:45,614 - INFO : 
2013-01-05 19:58:45,614 - INFO : 
2013-01-05 19:58:45,614 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' 'OMX_CommandStateSet' 'OMX_StateExecuting' '0']
2013-01-05 19:58:45,614 - INFO : 
2013-01-05 19:58:45,615 - INFO : 
2013-01-05 19:58:45,615 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' -> 'OMX_ErrorNone']
2013-01-05 19:58:45,615 - INFO : 
2013-01-05 19:58:45,615 - INFO : 
2013-01-05 19:58:45,617 - INFO : 
2013-01-05 19:58:45,617 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-01-05 19:58:45,619 - INFO : 
2013-01-05 19:58:45,619 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-01-05 19:58:45,624 - INFO : 
2013-01-05 19:58:45,624 - INFO : 
2013-01-05 19:58:45,624 - INFO : 
2013-01-05 19:58:45,624 - INFO : 
2013-01-05 19:58:45,624 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-01-05 19:58:45,625 - INFO : 
2013-01-05 19:58:45,625 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' has already been received OK]
2013-01-05 19:58:45,632 - INFO : 
2013-01-05 19:58:45,632 - INFO : 
2013-01-05 19:58:45,632 - INFO : 
2013-01-05 19:58:45,632 - INFO : 
2013-01-05 19:58:45,632 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventBufferFlag' '0' '1']
2013-01-05 19:58:45,632 - INFO : 
2013-01-05 19:58:45,632 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventBufferFlag' from 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 20:02:12,404 - INFO : 
2013-01-05 20:02:12,405 - INFO : 
2013-01-05 20:02:12,405 - INFO : 
2013-01-05 20:02:12,405 - INFO : 
2013-01-05 20:02:12,405 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-01-05 20:02:12,405 - INFO : 
2013-01-05 20:02:12,405 - INFO : 	[Received -> 'OMX_EventBufferFlag' Port '0']
2013-01-05 20:02:14,571 - INFO : 
2013-01-05 20:02:14,571 - INFO : 
2013-01-05 20:02:14,571 - INFO : 
2013-01-05 20:02:14,572 - INFO : 
2013-01-05 20:02:14,572 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 20:02:14,572 - INFO : 
2013-01-05 20:02:14,572 - INFO : 	[Received -> 'OMX_EventBufferFlag' Port '1']
2013-01-05 20:02:14,572 - INFO : 
2013-01-05 20:02:14,572 - INFO : 
2013-01-05 20:02:14,572 - INFO : 
2013-01-05 20:02:14,572 - INFO : 
2013-01-05 20:02:14,572 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 20:02:14,572 - INFO : 
2013-01-05 20:02:14,572 - INFO : 	[Received -> 'OMX_EventBufferFlag' Port '1']
2013-01-05 20:02:14,925 - INFO : 
2013-01-05 20:02:14,925 - INFO : 
2013-01-05 20:02:14,925 - INFO : 
2013-01-05 20:02:14,925 - INFO : 
2013-01-05 20:02:14,925 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 20:02:14,925 - INFO : 
2013-01-05 20:02:14,925 - INFO : 	[Received -> 'OMX_EventBufferFlag' Port '0']
2013-01-05 20:02:14,957 - INFO : 
2013-01-05 20:02:14,957 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventBufferFlag' has been received OK]
2013-01-05 20:02:14,968 - INFO : 
2013-01-05 20:02:14,968 - INFO : 
2013-01-05 20:02:14,968 - INFO : 
2013-01-05 20:02:14,968 - INFO : 
2013-01-05 20:02:14,968 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-01-05 20:02:14,969 - INFO : 
2013-01-05 20:02:14,969 - INFO : 
2013-01-05 20:02:14,969 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' -> 'OMX_ErrorNone']
2013-01-05 20:02:14,971 - INFO : 
2013-01-05 20:02:14,973 - INFO : 
2013-01-05 20:02:14,974 - INFO : 
2013-01-05 20:02:14,975 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-01-05 20:02:14,976 - INFO : 
2013-01-05 20:02:14,977 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 20:02:14,982 - INFO : 
2013-01-05 20:02:14,982 - INFO : 
2013-01-05 20:02:14,982 - INFO : 
2013-01-05 20:02:14,982 - INFO : 
2013-01-05 20:02:14,982 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-01-05 20:02:14,983 - INFO : 
2013-01-05 20:02:14,983 - INFO : 
2013-01-05 20:02:14,983 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-01-05 20:02:14,984 - INFO : 
2013-01-05 20:02:14,986 - INFO : 
2013-01-05 20:02:14,987 - INFO : 
2013-01-05 20:02:14,988 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 20:02:14,990 - INFO : 
2013-01-05 20:02:14,991 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 20:02:14,996 - INFO : 
2013-01-05 20:02:14,997 - INFO : 
2013-01-05 20:02:14,997 - INFO : 
2013-01-05 20:02:14,997 - INFO : 
2013-01-05 20:02:14,997 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 20:02:14,997 - INFO : 
2013-01-05 20:02:14,997 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' has already been received OK]
2013-01-05 20:02:15,009 - INFO : 
2013-01-05 20:02:15,009 - INFO : 
2013-01-05 20:02:15,009 - INFO : 
2013-01-05 20:02:15,009 - INFO : 
2013-01-05 20:02:15,009 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-01-05 20:02:15,010 - INFO : 
2013-01-05 20:02:15,010 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-01-05 20:02:15,021 - INFO : 
2013-01-05 20:02:15,021 - INFO : 
2013-01-05 20:02:15,021 - INFO : 
2013-01-05 20:02:15,022 - INFO : 
2013-01-05 20:02:15,022 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-01-05 20:02:15,022 - INFO : 
2013-01-05 20:02:15,022 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' -> 'OMX_ErrorNone']
2013-01-05 20:02:15,023 - INFO : 
2013-01-05 20:02:15,023 - INFO : 
2013-01-05 20:02:15,023 - INFO : 
2013-01-05 20:02:15,024 - INFO : 
2013-01-05 20:02:15,026 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 20:02:15,026 - INFO : 
2013-01-05 20:02:15,027 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 20:02:15,034 - INFO : 
2013-01-05 20:02:15,034 - INFO : 
2013-01-05 20:02:15,034 - INFO : 
2013-01-05 20:02:15,035 - INFO : 
2013-01-05 20:02:15,035 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 20:02:15,035 - INFO : 
2013-01-05 20:02:15,035 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.file_reader.binary']
2013-01-05 20:02:16,035 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' TIMEDOUT]
2013-01-05 20:02:16,046 - INFO : 
2013-01-05 20:02:16,046 - INFO : 
2013-01-05 20:02:16,047 - INFO : 
2013-01-05 20:02:16,047 - INFO : 
2013-01-05 20:02:16,047 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-01-05 20:02:16,047 - INFO : 
2013-01-05 20:02:16,047 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 20:02:17,048 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' TIMEDOUT]
2013-01-05 20:02:17,066 - INFO : 
2013-01-05 20:02:17,066 - INFO : 
2013-01-05 20:02:17,066 - INFO : 
2013-01-05 20:02:17,066 - INFO : 
2013-01-05 20:02:17,066 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' 'OMX_CommandStateSet' 'OMX_StateLoaded' '0']
2013-01-05 20:02:17,067 - INFO : 
2013-01-05 20:02:17,067 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' -> 'OMX_ErrorNone']
2013-01-05 20:02:17,075 - INFO : 
2013-01-05 20:02:17,076 - INFO : 
2013-01-05 20:02:17,076 - INFO : 
2013-01-05 20:02:17,076 - INFO : 
2013-01-05 20:02:17,076 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateLoaded' '0']
2013-01-05 20:02:17,076 - INFO : 
2013-01-05 20:02:17,076 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-01-05 20:02:17,084 - INFO : 
2013-01-05 20:02:17,084 - INFO : 
2013-01-05 20:02:17,084 - INFO : 
2013-01-05 20:02:17,084 - INFO : 
2013-01-05 20:02:17,084 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' 'OMX_CommandStateSet' 'OMX_StateLoaded' '0']
2013-01-05 20:02:17,084 - INFO : 
2013-01-05 20:02:17,084 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' -> 'OMX_ErrorNone']
2013-01-05 20:02:17,092 - INFO : 
2013-01-05 20:02:17,092 - INFO : 
2013-01-05 20:02:17,092 - INFO : 
2013-01-05 20:02:17,092 - INFO : 
2013-01-05 20:02:17,092 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-01-05 20:02:17,092 - INFO : 
2013-01-05 20:02:17,092 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 20:02:17,288 - INFO : 
2013-01-05 20:02:17,288 - INFO : 
2013-01-05 20:02:17,289 - INFO : 
2013-01-05 20:02:17,289 - INFO : 
2013-01-05 20:02:17,289 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 20:02:17,289 - INFO : 
2013-01-05 20:02:17,289 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-01-05 20:02:17,307 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' has been received OK]
2013-01-05 20:02:17,324 - INFO : 
2013-01-05 20:02:17,324 - INFO : 
2013-01-05 20:02:17,324 - INFO : 
2013-01-05 20:02:17,324 - INFO : 
2013-01-05 20:02:17,324 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-01-05 20:02:17,325 - INFO : 
2013-01-05 20:02:17,325 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 20:02:17,520 - INFO : 
2013-01-05 20:02:17,520 - INFO : 
2013-01-05 20:02:17,520 - INFO : 
2013-01-05 20:02:17,521 - INFO : 
2013-01-05 20:02:17,521 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 20:02:17,521 - INFO : 
2013-01-05 20:02:17,521 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-01-05 20:02:17,539 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' has been received OK]
2013-01-05 20:02:17,554 - INFO : 
2013-01-05 20:02:17,554 - INFO : 
2013-01-05 20:02:17,554 - INFO : 
2013-01-05 20:02:17,554 - INFO : 
2013-01-05 20:02:17,554 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-01-05 20:02:17,554 - INFO : 
2013-01-05 20:02:17,554 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.file_reader.binary']
2013-01-05 20:02:17,747 - INFO : 
2013-01-05 20:02:17,747 - INFO : 
2013-01-05 20:02:17,747 - INFO : 
2013-01-05 20:02:17,748 - INFO : 
2013-01-05 20:02:17,748 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-01-05 20:02:17,748 - INFO : 
2013-01-05 20:02:17,748 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-01-05 20:02:17,769 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' has been received OK]
2013-01-05 20:02:17,784 - INFO : 
2013-01-05 20:02:17,784 - INFO : 
2013-01-05 20:02:17,784 - INFO : 
2013-01-05 20:02:17,784 - INFO : 
2013-01-05 20:02:17,784 - INFO : [OMX_FreeHandle 'OMX.Aratelia.audio_renderer.pcm']
2013-01-05 20:02:17,785 - INFO : 
2013-01-05 20:02:17,785 - INFO : [OMX_FreeHandle -> 'OMX_ErrorNone']
2013-01-05 20:02:17,793 - INFO : 
2013-01-05 20:02:17,793 - INFO : 
2013-01-05 20:02:17,793 - INFO : 
2013-01-05 20:02:17,793 - INFO : 
2013-01-05 20:02:17,794 - INFO : [OMX_FreeHandle 'OMX.Aratelia.audio_decoder.mp3']
2013-01-05 20:02:17,794 - INFO : 
2013-01-05 20:02:17,794 - INFO : [OMX_FreeHandle -> 'OMX_ErrorNone']
2013-01-05 20:02:17,801 - INFO : 
2013-01-05 20:02:17,801 - INFO : 
2013-01-05 20:02:17,801 - INFO : 
2013-01-05 20:02:17,801 - INFO : 
2013-01-05 20:02:17,801 - INFO : [OMX_FreeHandle 'OMX.Aratelia.file_reader.binary']
2013-01-05 20:02:17,801 - INFO : 
2013-01-05 20:02:17,801 - INFO : [OMX_FreeHandle -> 'OMX_ErrorNone']
2013-01-05 20:02:17,810 - INFO : 
2013-01-05 20:02:17,810 - INFO : 
2013-01-05 20:02:17,810 - INFO : 
2013-01-05 20:02:17,810 - INFO : 
2013-01-05 20:02:17,810 - INFO : [OMX_Deinit]
2013-01-05 20:02:17,812 - INFO : 
2013-01-05 20:02:17,812 - INFO : [OMX_Deinit -> 'OMX_ErrorNone']
```
