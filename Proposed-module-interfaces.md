# Demuxer

## OGVPacket

* data: ArrayBuffer
** Uint8Array? BufferProvider?
* timestamp: number
** clarify whether this is start timestamp or end timestamp?
** may want both
* isKey: boolean

## OGVDemuxer

* loadedMetadata: Boolean
* duration: number
* hasAudio: Boolean
* audioCodec: string|null
 * "vorbis", "opus", etc
* audioReady: Boolean
* audioTimestamp: number
* hasVideo: Boolean
* videoCodec: string|null
 * "theora", "vp8", etc
* frameReady: Boolean
* frameTimestamp: number
* keyframeTimestamp: number
* processing:boolean
* seekable:boolean
* init():Promise
* dequeueVideoPacket():Promise&lt;OGVPacket>
* dequeueAudioPacket():Promise&lt;OGVPacket>
* getKeypointOffset(timeSeconds:number):Promise&lt;byteOffset:number>
* flush():Promise
* close()

# Audio

## OGVAudioFormat

* channels: number
* rate: number

## OGVAudioBuffer

* Array&lt;Float32Array>

## OGVAudioDecoder

* loadedMetadata : Boolean
* audioFormat: OGVAudioFormat|null
* audioBuffer: OGVAudioBuffer|null
* init(): Promise
* processHeader(buffer:ArrayBuffer):Promise&lt;ok:boolean>
* processAudio(buffer:ArrayBuffer):Promise&lt;ok:boolean>
* close():void

# Video

## OGVPoint
* x: number
* y: number

## OGVSize
* width: number
* height: number

## OGVRect
* top: number
* left: number
* width: number
* height: number

## OGVVideoFormat

* frameSize: OGVSize
 * size of the raw YUV frames
 * merge old frameWidth/frameHeight
* cropRect: OGVRect
 * visible area, in frameSize units
 * merge old picX, picY, picWidth, picHeight
* displaySize: OGVSize
 * size to display the visible area in, in display units
 * merge old displayWidth, displayHeight
* chromaSubsampling: OGVPoint
 * merge old hdec/vdec, but switch to ratios maybe?
 * 4:4:4 -> {x: 1, y: 1}
 * 4:2:2 -> {x: 2, y: 1}
 * 4:1:1 -> {x: 4, y: 1}
 * 4:2:0 -> {x: 2, y: 2}

## OGVPlaneBuffer
* bytes: UInt8Array
** maybe use a raw buffer provider or something?
* stride: number

## OGVFrameBuffer
* format: OGVVideoFormat
* Y: OGVPlaneBuffer
* Cb: OGVPlaneBuffer
* Cr: OGVPlaneBuffer

## OGVVideoDecoder
* loadedMetadata: Boolean
* videoFormat: OGVVideoFormat|null
* frameBuffer: OGVFrameBuffer|null
* init(): Promise
* processHeader(buffer:ArrayBuffer):Promise&lt;ok:boolean>
* processFrame(buffer:ArrayBuffer):Promise&lt;ok:boolean>
* close():void
