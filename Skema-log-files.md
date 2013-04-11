**[[Home]]** | **[[Tizonia OpenMAX IL]]** | **[[Skema]]** | **[[Implementation Status]]** | **[[RoadMap]]** | **[[Continuous Integration]]** | **[[Acknowledgements]]**

## Example log file

This is the output produced by Skema after running the `mp3playback` XML suite.
```
2013-04-05 02:00:50,172 - INFO : log
2013-04-05 02:00:50,174 - INFO : [Use Case : 'Mp3Playback101']
2013-04-05 02:00:50,175 - INFO : 
2013-04-05 02:00:50,175 - INFO : 
2013-04-05 02:00:50,175 - INFO : 
2013-04-05 02:00:50,175 - INFO : 
2013-04-05 02:00:50,175 - INFO : [OMX_Init]
2013-04-05 02:00:50,218 - INFO : 
2013-04-05 02:00:50,218 - INFO : [OMX_Init -> 'OMX_ErrorNone']
2013-04-05 02:00:50,219 - INFO : 
2013-04-05 02:00:50,219 - INFO : 
2013-04-05 02:00:50,219 - INFO : 
2013-04-05 02:00:50,219 - INFO : 
2013-04-05 02:00:50,219 - INFO : [OMX_GetHandle 'OMX.Aratelia.file_reader.binary' Expected 'OMX_ErrorNone']
2013-04-05 02:00:50,222 - INFO : 
2013-04-05 02:00:50,222 - INFO : [OMX_GetHandle -> 'OMX_ErrorNone']
2013-04-05 02:00:50,222 - INFO : 
2013-04-05 02:00:50,222 - INFO : 
2013-04-05 02:00:50,222 - INFO : 
2013-04-05 02:00:50,222 - INFO : 
2013-04-05 02:00:50,223 - INFO : [OMX_GetHandle 'OMX.Aratelia.audio_renderer.pcm' Expected 'OMX_ErrorNone']
2013-04-05 02:00:50,224 - INFO : 
2013-04-05 02:00:50,224 - INFO : [OMX_GetHandle -> 'OMX_ErrorNone']
2013-04-05 02:00:50,225 - INFO : 
2013-04-05 02:00:50,225 - INFO : 
2013-04-05 02:00:50,225 - INFO : 
2013-04-05 02:00:50,225 - INFO : 
2013-04-05 02:00:50,225 - INFO : [OMX_GetHandle 'OMX.Aratelia.audio_decoder.mp3' Expected 'OMX_ErrorNone']
2013-04-05 02:00:50,227 - INFO : 
2013-04-05 02:00:50,227 - INFO : [OMX_GetHandle -> 'OMX_ErrorNone']
2013-04-05 02:00:50,228 - INFO : 
2013-04-05 02:00:50,228 - INFO : 
2013-04-05 02:00:50,228 - INFO : 
2013-04-05 02:00:50,229 - INFO : 
2013-04-05 02:00:50,229 - INFO : [OMX_GetComponentVersion 'OMX.Aratelia.file_reader.binary']
2013-04-05 02:00:50,229 - INFO : 
2013-04-05 02:00:50,229 - INFO : 	[Component Version]
2013-04-05 02:00:50,230 - INFO : 		[nVersionMajor -> '1']
2013-04-05 02:00:50,230 - INFO : 		[nVersionMinor -> '0']
2013-04-05 02:00:50,230 - INFO : 		[nRevision -> '0']
2013-04-05 02:00:50,230 - INFO : 		[nStep -> '0']
2013-04-05 02:00:50,230 - INFO : 
2013-04-05 02:00:50,230 - INFO : 	[Spec Version]
2013-04-05 02:00:50,231 - INFO : 		[nVersionMajor -> '1']
2013-04-05 02:00:50,231 - INFO : 		[nVersionMinor -> '2']
2013-04-05 02:00:50,231 - INFO : 		[nRevision -> '0']
2013-04-05 02:00:50,231 - INFO : 		[nStep -> '0']
2013-04-05 02:00:50,231 - INFO : 
2013-04-05 02:00:50,232 - INFO : [OMX_GetComponentVersion -> 'OMX_ErrorNone']
2013-04-05 02:00:50,232 - INFO : 
2013-04-05 02:00:50,233 - INFO : 
2013-04-05 02:00:50,233 - INFO : 
2013-04-05 02:00:50,233 - INFO : 
2013-04-05 02:00:50,233 - INFO : [OMX_GetComponentVersion 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:00:50,233 - INFO : 
2013-04-05 02:00:50,234 - INFO : 	[Component Version]
2013-04-05 02:00:50,234 - INFO : 		[nVersionMajor -> '1']
2013-04-05 02:00:50,234 - INFO : 		[nVersionMinor -> '0']
2013-04-05 02:00:50,234 - INFO : 		[nRevision -> '0']
2013-04-05 02:00:50,234 - INFO : 		[nStep -> '0']
2013-04-05 02:00:50,234 - INFO : 
2013-04-05 02:00:50,235 - INFO : 	[Spec Version]
2013-04-05 02:00:50,235 - INFO : 		[nVersionMajor -> '1']
2013-04-05 02:00:50,235 - INFO : 		[nVersionMinor -> '2']
2013-04-05 02:00:50,235 - INFO : 		[nRevision -> '0']
2013-04-05 02:00:50,235 - INFO : 		[nStep -> '0']
2013-04-05 02:00:50,236 - INFO : 
2013-04-05 02:00:50,236 - INFO : [OMX_GetComponentVersion -> 'OMX_ErrorNone']
2013-04-05 02:00:50,237 - INFO : 
2013-04-05 02:00:50,237 - INFO : 
2013-04-05 02:00:50,237 - INFO : 
2013-04-05 02:00:50,237 - INFO : 
2013-04-05 02:00:50,237 - INFO : [OMX_GetComponentVersion 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:00:50,238 - INFO : 
2013-04-05 02:00:50,238 - INFO : 	[Component Version]
2013-04-05 02:00:50,238 - INFO : 		[nVersionMajor -> '1']
2013-04-05 02:00:50,238 - INFO : 		[nVersionMinor -> '0']
2013-04-05 02:00:50,239 - INFO : 		[nRevision -> '0']
2013-04-05 02:00:50,239 - INFO : 		[nStep -> '0']
2013-04-05 02:00:50,239 - INFO : 
2013-04-05 02:00:50,239 - INFO : 	[Spec Version]
2013-04-05 02:00:50,240 - INFO : 		[nVersionMajor -> '1']
2013-04-05 02:00:50,240 - INFO : 		[nVersionMinor -> '2']
2013-04-05 02:00:50,240 - INFO : 		[nRevision -> '0']
2013-04-05 02:00:50,240 - INFO : 		[nStep -> '0']
2013-04-05 02:00:50,240 - INFO : 
2013-04-05 02:00:50,240 - INFO : [OMX_GetComponentVersion -> 'OMX_ErrorNone']
2013-04-05 02:00:50,241 - INFO : 
2013-04-05 02:00:50,241 - INFO : 
2013-04-05 02:00:50,241 - INFO : 
2013-04-05 02:00:50,241 - INFO : 
2013-04-05 02:00:50,241 - INFO : [OMX_GetParameter 'OMX_IndexParamPortDefinition' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-04-05 02:00:50,242 - INFO : 
2013-04-05 02:00:50,242 - INFO : 	[struct_OMX_PARAM_PORTDEFINITIONTYPE]
2013-04-05 02:00:50,242 - INFO : 	[nSize -> '168']
2013-04-05 02:00:50,243 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,243 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,243 - INFO : 	[eDir -> 'OMX_DirInput']
2013-04-05 02:00:50,243 - INFO : 	[nBufferCountActual -> '2']
2013-04-05 02:00:50,243 - INFO : 	[nBufferCountMin -> '2']
2013-04-05 02:00:50,244 - INFO : 	[nBufferSize -> '1024']
2013-04-05 02:00:50,244 - INFO : 	[bEnabled -> '1']
2013-04-05 02:00:50,244 - INFO : 	[bPopulated -> '0']
2013-04-05 02:00:50,244 - INFO : 	[eDomain -> 'OMX_PortDomainAudio']
2013-04-05 02:00:50,244 - INFO : 	[struct_OMX_AUDIO_PORTDEFINITIONTYPE]
2013-04-05 02:00:50,244 - INFO : 		[pNativeRender -> 'None']
2013-04-05 02:00:50,245 - INFO : 		[bFlagErrorConcealment -> '0']
2013-04-05 02:00:50,245 - INFO : 		[eEncoding -> 'OMX_AUDIO_CodingPCM']
2013-04-05 02:00:50,245 - INFO : 	[bBuffersContiguous -> '0']
2013-04-05 02:00:50,245 - INFO : 	[nBufferAlignment -> '0']
2013-04-05 02:00:50,245 - INFO : 
2013-04-05 02:00:50,246 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,246 - INFO : 
2013-04-05 02:00:50,247 - INFO : 
2013-04-05 02:00:50,247 - INFO : 
2013-04-05 02:00:50,247 - INFO : 
2013-04-05 02:00:50,247 - INFO : [OMX_SetParameter 'OMX_IndexParamPortDefinition' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-04-05 02:00:50,248 - INFO : 
2013-04-05 02:00:50,248 - INFO : 	[struct_OMX_PARAM_PORTDEFINITIONTYPE]
2013-04-05 02:00:50,249 - INFO : 	[nSize -> '168']
2013-04-05 02:00:50,249 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,249 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,249 - INFO : 	[eDir -> 'OMX_DirInput']
2013-04-05 02:00:50,250 - INFO : 	[nBufferCountActual -> '4']
2013-04-05 02:00:50,250 - INFO : 	[nBufferCountMin -> '2']
2013-04-05 02:00:50,250 - INFO : 	[nBufferSize -> '1024']
2013-04-05 02:00:50,250 - INFO : 	[bEnabled -> '1']
2013-04-05 02:00:50,250 - INFO : 	[bPopulated -> '0']
2013-04-05 02:00:50,251 - INFO : 	[eDomain -> 'OMX_PortDomainAudio']
2013-04-05 02:00:50,251 - INFO : 	[struct_OMX_AUDIO_PORTDEFINITIONTYPE]
2013-04-05 02:00:50,251 - INFO : 		[pNativeRender -> 'None']
2013-04-05 02:00:50,251 - INFO : 		[bFlagErrorConcealment -> '0']
2013-04-05 02:00:50,251 - INFO : 		[eEncoding -> 'OMX_AUDIO_CodingPCM']
2013-04-05 02:00:50,251 - INFO : 	[bBuffersContiguous -> '0']
2013-04-05 02:00:50,251 - INFO : 	[nBufferAlignment -> '0']
2013-04-05 02:00:50,251 - INFO : 
2013-04-05 02:00:50,251 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,252 - INFO : 
2013-04-05 02:00:50,252 - INFO : 
2013-04-05 02:00:50,252 - INFO : 
2013-04-05 02:00:50,252 - INFO : 
2013-04-05 02:00:50,252 - INFO : [OMX_GetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-04-05 02:00:50,252 - INFO : 
2013-04-05 02:00:50,252 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-04-05 02:00:50,253 - INFO : 	[nSize -> '32']
2013-04-05 02:00:50,253 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,253 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,253 - INFO : 	[eBufferSupplier -> '1']
2013-04-05 02:00:50,253 - INFO : 
2013-04-05 02:00:50,253 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,253 - INFO : 
2013-04-05 02:00:50,253 - INFO : 
2013-04-05 02:00:50,253 - INFO : 
2013-04-05 02:00:50,253 - INFO : 
2013-04-05 02:00:50,253 - INFO : [OMX_SetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-04-05 02:00:50,254 - INFO : 
2013-04-05 02:00:50,254 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-04-05 02:00:50,254 - INFO : 	[nSize -> '32']
2013-04-05 02:00:50,254 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,254 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,254 - INFO : 	[eBufferSupplier -> '2']
2013-04-05 02:00:50,255 - INFO : 
2013-04-05 02:00:50,255 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,255 - INFO : 
2013-04-05 02:00:50,255 - INFO : 
2013-04-05 02:00:50,255 - INFO : 
2013-04-05 02:00:50,255 - INFO : 
2013-04-05 02:00:50,255 - INFO : [OMX_GetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_decoder.mp3:Port-0']
2013-04-05 02:00:50,256 - INFO : 
2013-04-05 02:00:50,256 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-04-05 02:00:50,256 - INFO : 	[nSize -> '32']
2013-04-05 02:00:50,256 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,256 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,256 - INFO : 	[eBufferSupplier -> '1']
2013-04-05 02:00:50,256 - INFO : 
2013-04-05 02:00:50,256 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,257 - INFO : 
2013-04-05 02:00:50,257 - INFO : 
2013-04-05 02:00:50,257 - INFO : 
2013-04-05 02:00:50,257 - INFO : 
2013-04-05 02:00:50,257 - INFO : [OMX_SetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_decoder.mp3:Port-0']
2013-04-05 02:00:50,257 - INFO : 
2013-04-05 02:00:50,257 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-04-05 02:00:50,258 - INFO : 	[nSize -> '32']
2013-04-05 02:00:50,258 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,258 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,258 - INFO : 	[eBufferSupplier -> '2']
2013-04-05 02:00:50,258 - INFO : 
2013-04-05 02:00:50,258 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,258 - INFO : 
2013-04-05 02:00:50,258 - INFO : 
2013-04-05 02:00:50,258 - INFO : 
2013-04-05 02:00:50,258 - INFO : 
2013-04-05 02:00:50,258 - INFO : [OMX_GetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_decoder.mp3:Port-1']
2013-04-05 02:00:50,259 - INFO : 
2013-04-05 02:00:50,259 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-04-05 02:00:50,259 - INFO : 	[nSize -> '32']
2013-04-05 02:00:50,259 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,259 - INFO : 	[nPortIndex -> '1']
2013-04-05 02:00:50,259 - INFO : 	[eBufferSupplier -> '1']
2013-04-05 02:00:50,259 - INFO : 
2013-04-05 02:00:50,259 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,260 - INFO : 
2013-04-05 02:00:50,260 - INFO : 
2013-04-05 02:00:50,260 - INFO : 
2013-04-05 02:00:50,260 - INFO : 
2013-04-05 02:00:50,260 - INFO : [OMX_SetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.audio_decoder.mp3:Port-1']
2013-04-05 02:00:50,260 - INFO : 
2013-04-05 02:00:50,261 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-04-05 02:00:50,261 - INFO : 	[nSize -> '32']
2013-04-05 02:00:50,261 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,261 - INFO : 	[nPortIndex -> '1']
2013-04-05 02:00:50,261 - INFO : 	[eBufferSupplier -> '2']
2013-04-05 02:00:50,261 - INFO : 
2013-04-05 02:00:50,261 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,261 - INFO : 
2013-04-05 02:00:50,261 - INFO : 
2013-04-05 02:00:50,261 - INFO : 
2013-04-05 02:00:50,261 - INFO : 
2013-04-05 02:00:50,261 - INFO : [OMX_GetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.file_reader.binary:Port-0']
2013-04-05 02:00:50,262 - INFO : 
2013-04-05 02:00:50,262 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-04-05 02:00:50,262 - INFO : 	[nSize -> '32']
2013-04-05 02:00:50,262 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,262 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,262 - INFO : 	[eBufferSupplier -> '1']
2013-04-05 02:00:50,262 - INFO : 
2013-04-05 02:00:50,262 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,263 - INFO : 
2013-04-05 02:00:50,263 - INFO : 
2013-04-05 02:00:50,263 - INFO : 
2013-04-05 02:00:50,263 - INFO : 
2013-04-05 02:00:50,263 - INFO : [OMX_SetParameter 'OMX_IndexParamCompBufferSupplier' 'OMX.Aratelia.file_reader.binary:Port-0']
2013-04-05 02:00:50,264 - INFO : 
2013-04-05 02:00:50,264 - INFO : 	[struct_OMX_PARAM_BUFFERSUPPLIERTYPE]
2013-04-05 02:00:50,264 - INFO : 	[nSize -> '32']
2013-04-05 02:00:50,264 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,264 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,264 - INFO : 	[eBufferSupplier -> '2']
2013-04-05 02:00:50,264 - INFO : 
2013-04-05 02:00:50,264 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,264 - INFO : 
2013-04-05 02:00:50,265 - INFO : 
2013-04-05 02:00:50,265 - INFO : 
2013-04-05 02:00:50,265 - INFO : 
2013-04-05 02:00:50,265 - INFO : [OMX_GetParameter 'OMX_IndexParamAudioPcm' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-04-05 02:00:50,265 - INFO : 
2013-04-05 02:00:50,265 - INFO : 	[struct_OMX_AUDIO_PARAM_PCMMODETYPE]
2013-04-05 02:00:50,265 - INFO : 	[nSize -> '216']
2013-04-05 02:00:50,265 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,265 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,266 - INFO : 	[nChannels -> '2']
2013-04-05 02:00:50,266 - INFO : 	[eNumData -> '0']
2013-04-05 02:00:50,266 - INFO : 	[eEndian -> '1']
2013-04-05 02:00:50,266 - INFO : 	[bInterleaved -> '1']
2013-04-05 02:00:50,266 - INFO : 	[nBitPerSample -> '16']
2013-04-05 02:00:50,266 - INFO : 	[nSamplingRate -> '48000']
2013-04-05 02:00:50,266 - INFO : 	[ePCMMode -> '0']
2013-04-05 02:00:50,266 - INFO : 	[eChannelMapping -> '<skema.omxil12.c_int_Array_36 object at 0x235bc20>']
2013-04-05 02:00:50,266 - INFO : 
2013-04-05 02:00:50,266 - INFO : [OMX_GetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,267 - INFO : 
2013-04-05 02:00:50,267 - INFO : 
2013-04-05 02:00:50,267 - INFO : 
2013-04-05 02:00:50,267 - INFO : 
2013-04-05 02:00:50,267 - INFO : [OMX_SetParameter 'OMX_IndexParamAudioPcm' 'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-04-05 02:00:50,268 - INFO : 
2013-04-05 02:00:50,269 - INFO : 	[struct_OMX_AUDIO_PARAM_PCMMODETYPE]
2013-04-05 02:00:50,269 - INFO : 	[nSize -> '216']
2013-04-05 02:00:50,269 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,269 - INFO : 	[nPortIndex -> '0']
2013-04-05 02:00:50,270 - INFO : 	[nChannels -> '2']
2013-04-05 02:00:50,270 - INFO : 	[eNumData -> '0']
2013-04-05 02:00:50,270 - INFO : 	[eEndian -> '0']
2013-04-05 02:00:50,270 - INFO : 	[bInterleaved -> '1']
2013-04-05 02:00:50,270 - INFO : 	[nBitPerSample -> '16']
2013-04-05 02:00:50,270 - INFO : 	[nSamplingRate -> '44100']
2013-04-05 02:00:50,270 - INFO : 	[ePCMMode -> '0']
2013-04-05 02:00:50,271 - INFO : 	[eChannelMapping -> '<skema.omxil12.c_int_Array_36 object at 0x235bc20>']
2013-04-05 02:00:50,271 - INFO : 
2013-04-05 02:00:50,271 - INFO : [OMX_SetParameter -> 'OMX_ErrorNone']
2013-04-05 02:00:50,271 - INFO : 
2013-04-05 02:00:50,272 - INFO : 
2013-04-05 02:00:50,272 - INFO : 
2013-04-05 02:00:50,272 - INFO : 
2013-04-05 02:00:50,272 - INFO : [OMX_GetContentURI 'OMX_IndexParamContentURI' 'OMX.Aratelia.file_reader.binary:Port-0']
2013-04-05 02:00:50,272 - INFO : 
2013-04-05 02:00:50,272 - INFO : 	[struct_OMX_PARAM_CONTENTURITYPE]
2013-04-05 02:00:50,272 - INFO : 	[nSize -> '272']
2013-04-05 02:00:50,273 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,273 - INFO : 	[contentURI -> '/home/juanrubio/work/media_old/mp3/fight4u_short.mp3']
2013-04-05 02:00:50,273 - INFO : 
2013-04-05 02:00:50,273 - INFO : [OMX_GetContentURI -> 'OMX_ErrorNone']
2013-04-05 02:00:50,274 - INFO : 
2013-04-05 02:00:50,274 - INFO : 
2013-04-05 02:00:50,274 - INFO : 
2013-04-05 02:00:50,274 - INFO : 
2013-04-05 02:00:50,274 - INFO : [OMX_SetContentURI 'OMX_IndexParamContentURI' 'OMX.Aratelia.file_reader.binary:Port-0' '/home/juanrubio/temp/tizonia-test-media/mp3/riff_rock.mp3']
2013-04-05 02:00:50,275 - INFO : 
2013-04-05 02:00:50,275 - INFO : 	[struct_OMX_PARAM_CONTENTURITYPE]
2013-04-05 02:00:50,275 - INFO : 	[nSize -> '272']
2013-04-05 02:00:50,276 - INFO : 	[nVersion -> '00000201']
2013-04-05 02:00:50,276 - INFO : 	[contentURI -> '/home/juanrubio/temp/tizonia-test-media/mp3/riff_rock.mp3']
2013-04-05 02:00:50,276 - INFO : 
2013-04-05 02:00:50,276 - INFO : [OMX_SetContentURI -> 'OMX_ErrorNone']
2013-04-05 02:00:50,277 - INFO : 
2013-04-05 02:00:50,277 - INFO : 
2013-04-05 02:00:50,277 - INFO : 
2013-04-05 02:00:50,277 - INFO : 
2013-04-05 02:00:50,277 - INFO : [OMX_SetupTunnel 'OMX.Aratelia.file_reader.binary:Port-0' <->  'OMX.Aratelia.audio_decoder.mp3:Port-0']
2013-04-05 02:00:50,278 - INFO : 
2013-04-05 02:00:50,278 - INFO : [OMX_SetupTunnel -> 'OMX_ErrorNone']
2013-04-05 02:00:50,279 - INFO : 
2013-04-05 02:00:50,279 - INFO : 
2013-04-05 02:00:50,279 - INFO : 
2013-04-05 02:00:50,279 - INFO : 
2013-04-05 02:00:50,279 - INFO : [OMX_SetupTunnel 'OMX.Aratelia.audio_decoder.mp3:Port-1' <->  'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-04-05 02:00:50,280 - INFO : 
2013-04-05 02:00:50,280 - INFO : [OMX_SetupTunnel -> 'OMX_ErrorNone']
2013-04-05 02:00:50,281 - INFO : 
2013-04-05 02:00:50,281 - INFO : 
2013-04-05 02:00:50,281 - INFO : 
2013-04-05 02:00:50,281 - INFO : 
2013-04-05 02:00:50,282 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-04-05 02:00:50,282 - INFO : 
2013-04-05 02:00:50,283 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' -> 'OMX_ErrorNone']
2013-04-05 02:00:50,283 - INFO : 
2013-04-05 02:00:50,284 - INFO : 
2013-04-05 02:00:50,284 - INFO : 
2013-04-05 02:00:50,284 - INFO : 
2013-04-05 02:00:50,284 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-04-05 02:00:50,285 - INFO : 
2013-04-05 02:00:50,285 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-04-05 02:00:50,286 - INFO : 
2013-04-05 02:00:50,286 - INFO : 
2013-04-05 02:00:50,286 - INFO : 
2013-04-05 02:00:50,286 - INFO : 
2013-04-05 02:00:50,286 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:00:50,287 - INFO : 
2013-04-05 02:00:50,287 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:00:50,753 - INFO : 
2013-04-05 02:00:50,753 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' received OK]
2013-04-05 02:00:50,753 - INFO : 
2013-04-05 02:00:50,754 - INFO : 
2013-04-05 02:00:50,754 - INFO : 
2013-04-05 02:00:50,754 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:00:50,754 - INFO : 
2013-04-05 02:00:50,755 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:00:50,755 - INFO : 
2013-04-05 02:00:50,756 - INFO : 
2013-04-05 02:00:50,756 - INFO : 
2013-04-05 02:00:50,756 - INFO : 
2013-04-05 02:00:50,756 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-04-05 02:00:50,757 - INFO : 
2013-04-05 02:00:50,757 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' -> 'OMX_ErrorNone']
2013-04-05 02:00:50,758 - INFO : 
2013-04-05 02:00:50,758 - INFO : 
2013-04-05 02:00:50,758 - INFO : 
2013-04-05 02:00:50,758 - INFO : 
2013-04-05 02:00:50,758 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:00:50,759 - INFO : 
2013-04-05 02:00:50,759 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:00:51,029 - INFO : 
2013-04-05 02:00:51,029 - INFO : 
2013-04-05 02:00:51,030 - INFO : 
2013-04-05 02:00:51,030 - INFO : 
2013-04-05 02:00:51,030 - INFO : 
2013-04-05 02:00:51,030 - INFO : 
2013-04-05 02:00:51,030 - INFO : 
2013-04-05 02:00:51,030 - INFO : 
2013-04-05 02:00:51,030 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-04-05 02:00:51,031 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:00:51,031 - INFO : 
2013-04-05 02:00:51,031 - INFO : 
2013-04-05 02:00:51,031 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:00:51,031 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:00:51,073 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' received OK]
2013-04-05 02:00:51,075 - INFO : 
2013-04-05 02:00:51,075 - INFO : 
2013-04-05 02:00:51,075 - INFO : 
2013-04-05 02:00:51,075 - INFO : 
2013-04-05 02:00:51,075 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:00:51,076 - INFO : 
2013-04-05 02:00:51,076 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' was received OK]
2013-04-05 02:00:51,077 - INFO : 
2013-04-05 02:00:51,077 - INFO : 
2013-04-05 02:00:51,077 - INFO : 
2013-04-05 02:00:51,077 - INFO : 
2013-04-05 02:00:51,077 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' 'OMX_CommandStateSet' 'OMX_StateExecuting' '0']
2013-04-05 02:00:51,078 - INFO : 
2013-04-05 02:00:51,078 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' -> 'OMX_ErrorNone']
2013-04-05 02:00:51,079 - INFO : 
2013-04-05 02:00:51,079 - INFO : 
2013-04-05 02:00:51,079 - INFO : 
2013-04-05 02:00:51,079 - INFO : 
2013-04-05 02:00:51,079 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-04-05 02:00:51,079 - INFO : 
2013-04-05 02:00:51,079 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:00:51,082 - INFO : 
2013-04-05 02:00:51,082 - INFO : 
2013-04-05 02:00:51,082 - INFO : 
2013-04-05 02:00:51,082 - INFO : 
2013-04-05 02:00:51,082 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:00:51,082 - INFO : 
2013-04-05 02:00:51,083 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' received OK]
2013-04-05 02:00:51,083 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-04-05 02:00:51,084 - INFO : 
2013-04-05 02:00:51,084 - INFO : 
2013-04-05 02:00:51,084 - INFO : 
2013-04-05 02:00:51,084 - INFO : 
2013-04-05 02:00:51,085 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateExecuting' '0']
2013-04-05 02:00:51,085 - INFO : 
2013-04-05 02:00:51,086 - INFO : 
2013-04-05 02:00:51,086 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-04-05 02:00:51,086 - INFO : 
2013-04-05 02:00:51,086 - INFO : 
2013-04-05 02:00:51,087 - INFO : 
2013-04-05 02:00:51,087 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:00:51,088 - INFO : 
2013-04-05 02:00:51,088 - INFO : 
2013-04-05 02:00:51,088 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-04-05 02:00:51,088 - INFO : 
2013-04-05 02:00:51,088 - INFO : 
2013-04-05 02:00:51,089 - INFO : 
2013-04-05 02:00:51,089 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-04-05 02:00:51,089 - INFO : 
2013-04-05 02:00:51,089 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' was received OK]
2013-04-05 02:00:51,090 - INFO : 
2013-04-05 02:00:51,090 - INFO : 
2013-04-05 02:00:51,090 - INFO : 
2013-04-05 02:00:51,090 - INFO : 
2013-04-05 02:00:51,091 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' 'OMX_CommandStateSet' 'OMX_StateExecuting' '0']
2013-04-05 02:00:51,091 - INFO : 
2013-04-05 02:00:51,092 - INFO : 
2013-04-05 02:00:51,092 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' -> 'OMX_ErrorNone']
2013-04-05 02:00:51,092 - INFO : 
2013-04-05 02:00:51,092 - INFO : 
2013-04-05 02:00:51,093 - INFO : 
2013-04-05 02:00:51,093 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-04-05 02:00:51,093 - INFO : 
2013-04-05 02:00:51,093 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-04-05 02:00:51,093 - INFO : 
2013-04-05 02:00:51,094 - INFO : 
2013-04-05 02:00:51,094 - INFO : 
2013-04-05 02:00:51,094 - INFO : 
2013-04-05 02:00:51,094 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateExecuting']
2013-04-05 02:00:51,094 - INFO : 
2013-04-05 02:00:51,094 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' was received OK]
2013-04-05 02:00:51,095 - INFO : 
2013-04-05 02:00:51,095 - INFO : 
2013-04-05 02:00:51,095 - INFO : 
2013-04-05 02:00:51,095 - INFO : 
2013-04-05 02:00:51,095 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventBufferFlag' '0' '1']
2013-04-05 02:00:51,096 - INFO : 
2013-04-05 02:00:51,096 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventBufferFlag' from 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:01:41,886 - INFO : 
2013-04-05 02:01:41,886 - INFO : 
2013-04-05 02:01:41,886 - INFO : 
2013-04-05 02:01:41,887 - INFO : 
2013-04-05 02:01:41,887 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-04-05 02:01:41,887 - INFO : 
2013-04-05 02:01:41,887 - INFO : 	[Received -> 'OMX_EventBufferFlag' Port '0']
2013-04-05 02:01:42,999 - INFO : 
2013-04-05 02:01:43,000 - INFO : 
2013-04-05 02:01:43,000 - INFO : 
2013-04-05 02:01:43,000 - INFO : 
2013-04-05 02:01:43,000 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:01:43,000 - INFO : 
2013-04-05 02:01:43,000 - INFO : 	[Received -> 'OMX_EventBufferFlag' Port '1']
2013-04-05 02:01:43,119 - INFO : 
2013-04-05 02:01:43,119 - INFO : 
2013-04-05 02:01:43,119 - INFO : 
2013-04-05 02:01:43,120 - INFO : 
2013-04-05 02:01:43,120 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:01:43,120 - INFO : 
2013-04-05 02:01:43,120 - INFO : 	[Received -> 'OMX_EventBufferFlag' Port '0']
2013-04-05 02:01:43,167 - INFO : 
2013-04-05 02:01:43,167 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventBufferFlag' received OK]
2013-04-05 02:01:43,168 - INFO : 
2013-04-05 02:01:43,168 - INFO : 
2013-04-05 02:01:43,169 - INFO : 
2013-04-05 02:01:43,169 - INFO : 
2013-04-05 02:01:43,169 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-04-05 02:01:43,170 - INFO : 
2013-04-05 02:01:43,170 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' -> 'OMX_ErrorNone']
2013-04-05 02:01:43,171 - INFO : 
2013-04-05 02:01:43,171 - INFO : 
2013-04-05 02:01:43,171 - INFO : 
2013-04-05 02:01:43,171 - INFO : 
2013-04-05 02:01:43,172 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-04-05 02:01:43,172 - INFO : 
2013-04-05 02:01:43,172 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:01:43,173 - INFO : 
2013-04-05 02:01:43,173 - INFO : 
2013-04-05 02:01:43,173 - INFO : 
2013-04-05 02:01:43,173 - INFO : 
2013-04-05 02:01:43,173 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-04-05 02:01:43,174 - INFO : 
2013-04-05 02:01:43,175 - INFO : 
2013-04-05 02:01:43,175 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-04-05 02:01:43,176 - INFO : 
2013-04-05 02:01:43,176 - INFO : 
2013-04-05 02:01:43,177 - INFO : 
2013-04-05 02:01:43,177 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:01:43,177 - INFO : 
2013-04-05 02:01:43,177 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:01:43,178 - INFO : 
2013-04-05 02:01:43,178 - INFO : 
2013-04-05 02:01:43,178 - INFO : 
2013-04-05 02:01:43,178 - INFO : 
2013-04-05 02:01:43,178 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:01:43,179 - INFO : 
2013-04-05 02:01:43,179 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' was received OK]
2013-04-05 02:01:43,180 - INFO : 
2013-04-05 02:01:43,180 - INFO : 
2013-04-05 02:01:43,180 - INFO : 
2013-04-05 02:01:43,180 - INFO : 
2013-04-05 02:01:43,180 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' 'OMX_CommandStateSet' 'OMX_StateIdle' '0']
2013-04-05 02:01:43,181 - INFO : 
2013-04-05 02:01:43,182 - INFO : 
2013-04-05 02:01:43,182 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' -> 'OMX_ErrorNone']
2013-04-05 02:01:43,182 - INFO : 
2013-04-05 02:01:43,182 - INFO : 
2013-04-05 02:01:43,183 - INFO : 
2013-04-05 02:01:43,183 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:01:43,183 - INFO : 
2013-04-05 02:01:43,184 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:01:43,184 - INFO : 
2013-04-05 02:01:43,185 - INFO : 
2013-04-05 02:01:43,185 - INFO : 
2013-04-05 02:01:43,185 - INFO : 
2013-04-05 02:01:43,185 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:01:43,185 - INFO : 
2013-04-05 02:01:43,186 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' was received OK]
2013-04-05 02:01:43,187 - INFO : 
2013-04-05 02:01:43,187 - INFO : 
2013-04-05 02:01:43,187 - INFO : 
2013-04-05 02:01:43,187 - INFO : 
2013-04-05 02:01:43,187 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateIdle']
2013-04-05 02:01:43,188 - INFO : 
2013-04-05 02:01:43,188 - INFO : 	[OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' was received OK]
2013-04-05 02:01:43,189 - INFO : 
2013-04-05 02:01:43,189 - INFO : 
2013-04-05 02:01:43,189 - INFO : 
2013-04-05 02:01:43,189 - INFO : 
2013-04-05 02:01:43,189 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' 'OMX_CommandStateSet' 'OMX_StateLoaded' '0']
2013-04-05 02:01:43,190 - INFO : 
2013-04-05 02:01:43,190 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_renderer.pcm' -> 'OMX_ErrorNone']
2013-04-05 02:01:43,191 - INFO : 
2013-04-05 02:01:43,191 - INFO : 
2013-04-05 02:01:43,192 - INFO : 
2013-04-05 02:01:43,192 - INFO : 
2013-04-05 02:01:43,192 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' 'OMX_CommandStateSet' 'OMX_StateLoaded' '0']
2013-04-05 02:01:43,193 - INFO : 
2013-04-05 02:01:43,193 - INFO : [OMX_SendCommand 'OMX.Aratelia.audio_decoder.mp3' -> 'OMX_ErrorNone']
2013-04-05 02:01:43,194 - INFO : 
2013-04-05 02:01:43,194 - INFO : 
2013-04-05 02:01:43,194 - INFO : 
2013-04-05 02:01:43,194 - INFO : 
2013-04-05 02:01:43,195 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' 'OMX_CommandStateSet' 'OMX_StateLoaded' '0']
2013-04-05 02:01:43,195 - INFO : 
2013-04-05 02:01:43,195 - INFO : [OMX_SendCommand 'OMX.Aratelia.file_reader.binary' -> 'OMX_ErrorNone']
2013-04-05 02:01:43,196 - INFO : 
2013-04-05 02:01:43,196 - INFO : 
2013-04-05 02:01:43,197 - INFO : 
2013-04-05 02:01:43,197 - INFO : 
2013-04-05 02:01:43,197 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-04-05 02:01:43,197 - INFO : 
2013-04-05 02:01:43,197 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:01:43,454 - INFO : 
2013-04-05 02:01:43,454 - INFO : 
2013-04-05 02:01:43,454 - INFO : 
2013-04-05 02:01:43,455 - INFO : 
2013-04-05 02:01:43,455 - INFO : [EventHandler 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:01:43,455 - INFO : 
2013-04-05 02:01:43,455 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-04-05 02:01:43,462 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_renderer.pcm' 'OMX_EventCmdComplete' received OK]
2013-04-05 02:01:43,463 - INFO : 
2013-04-05 02:01:43,463 - INFO : 
2013-04-05 02:01:43,463 - INFO : 
2013-04-05 02:01:43,463 - INFO : 
2013-04-05 02:01:43,463 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-04-05 02:01:43,464 - INFO : 
2013-04-05 02:01:43,464 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:01:43,677 - INFO : 
2013-04-05 02:01:43,677 - INFO : 
2013-04-05 02:01:43,677 - INFO : 
2013-04-05 02:01:43,677 - INFO : 
2013-04-05 02:01:43,677 - INFO : [EventHandler 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:01:43,678 - INFO : 
2013-04-05 02:01:43,678 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-04-05 02:01:43,678 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.audio_decoder.mp3' 'OMX_EventCmdComplete' received OK]
2013-04-05 02:01:43,679 - INFO : 
2013-04-05 02:01:43,679 - INFO : 
2013-04-05 02:01:43,679 - INFO : 
2013-04-05 02:01:43,679 - INFO : 
2013-04-05 02:01:43,680 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-04-05 02:01:43,680 - INFO : 
2013-04-05 02:01:43,680 - INFO : 	[OMX_ExpectEvent Waiting for 'OMX_EventCmdComplete' from 'OMX.Aratelia.file_reader.binary']
2013-04-05 02:01:43,904 - INFO : 
2013-04-05 02:01:43,904 - INFO : 
2013-04-05 02:01:43,904 - INFO : 
2013-04-05 02:01:43,904 - INFO : 
2013-04-05 02:01:43,904 - INFO : [EventHandler 'OMX.Aratelia.file_reader.binary']
2013-04-05 02:01:43,905 - INFO : 
2013-04-05 02:01:43,905 - INFO : 	[Received -> 'OMX_EventCmdComplete' 'OMX_CommandStateSet' 'OMX_StateLoaded']
2013-04-05 02:01:43,945 - INFO : [OMX_ExpectEvent 'OMX.Aratelia.file_reader.binary' 'OMX_EventCmdComplete' received OK]
2013-04-05 02:01:43,946 - INFO : 
2013-04-05 02:01:43,946 - INFO : 
2013-04-05 02:01:43,946 - INFO : 
2013-04-05 02:01:43,946 - INFO : 
2013-04-05 02:01:43,946 - INFO : [OMX_TeardownTunnel 'OMX.Aratelia.file_reader.binary:Port-0' <->  'OMX.Aratelia.audio_decoder.mp3:Port-0']
2013-04-05 02:01:43,946 - INFO : 
2013-04-05 02:01:43,947 - INFO : [OMX_TeardownTunnel -> 'OMX_ErrorNone']
2013-04-05 02:01:43,948 - INFO : 
2013-04-05 02:01:43,948 - INFO : 
2013-04-05 02:01:43,948 - INFO : 
2013-04-05 02:01:43,948 - INFO : 
2013-04-05 02:01:43,948 - INFO : [OMX_TeardownTunnel 'OMX.Aratelia.audio_decoder.mp3:Port-1' <->  'OMX.Aratelia.audio_renderer.pcm:Port-0']
2013-04-05 02:01:43,949 - INFO : 
2013-04-05 02:01:43,949 - INFO : [OMX_TeardownTunnel -> 'OMX_ErrorNone']
2013-04-05 02:01:43,950 - INFO : 
2013-04-05 02:01:43,950 - INFO : 
2013-04-05 02:01:43,950 - INFO : 
2013-04-05 02:01:43,951 - INFO : 
2013-04-05 02:01:43,951 - INFO : [OMX_FreeHandle 'OMX.Aratelia.audio_renderer.pcm']
2013-04-05 02:01:43,951 - INFO : 
2013-04-05 02:01:43,952 - INFO : [OMX_FreeHandle -> 'OMX_ErrorNone']
2013-04-05 02:01:43,953 - INFO : 
2013-04-05 02:01:43,953 - INFO : 
2013-04-05 02:01:43,953 - INFO : 
2013-04-05 02:01:43,953 - INFO : 
2013-04-05 02:01:43,953 - INFO : [OMX_FreeHandle 'OMX.Aratelia.audio_decoder.mp3']
2013-04-05 02:01:43,954 - INFO : 
2013-04-05 02:01:43,954 - INFO : [OMX_FreeHandle -> 'OMX_ErrorNone']
2013-04-05 02:01:43,955 - INFO : 
2013-04-05 02:01:43,955 - INFO : 
2013-04-05 02:01:43,955 - INFO : 
2013-04-05 02:01:43,956 - INFO : 
2013-04-05 02:01:43,956 - INFO : [OMX_FreeHandle 'OMX.Aratelia.file_reader.binary']
2013-04-05 02:01:43,956 - INFO : 
2013-04-05 02:01:43,957 - INFO : [OMX_FreeHandle -> 'OMX_ErrorNone']
2013-04-05 02:01:43,958 - INFO : 
2013-04-05 02:01:43,958 - INFO : 
2013-04-05 02:01:43,958 - INFO : 
2013-04-05 02:01:43,958 - INFO : 
2013-04-05 02:01:43,958 - INFO : [OMX_Deinit]
2013-04-05 02:01:43,960 - INFO : 
2013-04-05 02:01:43,961 - INFO : [OMX_Deinit -> 'OMX_ErrorNone']
2013-04-05 02:01:43,961 - INFO : 
2013-04-05 02:01:43,961 - INFO : 
2013-04-05 02:01:43,961 - INFO : [-------------------------------------------------------------------]
2013-04-05 02:01:43,961 - INFO : 
2013-04-05 02:01:43,961 - INFO : [SUITE EXECUTION SUMMARY : 1 test cases executed -> 'OMX_ErrorNone']
2013-04-05 02:01:43,961 - INFO : 
2013-04-05 02:01:43,961 - INFO : [CASE : Mp3Playback101 (last tag was 'OMX_Deinit') -> 'OMX_ErrorNone']
2013-04-05 02:01:43,962 - INFO : 
2013-04-05 02:01:43,962 - INFO : [-------------------------------------------------------------------]
2013-04-05 02:01:43,962 - INFO : 
2013-04-05 02:01:43,962 - INFO : 
2013-04-05 02:01:43,962 - INFO : [Log files located in '/home/juanrubio/temp/Mp3Playback']
2013-04-05 02:01:43,962 - INFO : 

```
