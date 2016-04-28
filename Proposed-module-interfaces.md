# Demuxer

## OGVPacket

* data: ArrayBuffer
* timestamp: number
** clarify whether this is start timestamp or end timestamp?
** may want both
* isHeader: boolean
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
* process(data:ArrayBuffer):Promise&lt;more:boolean>
** specify the 'more' response better, maybe replace it
* dequeueVideoPacket():Promise&lt;packet:OGVPacket>
* dequeueAudioPacket():Promise&lt;packet:OGVPacket>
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
* format: OGVAudioFormat|null
* init(): Promise
* processHeader(packet:OGVPacket):Promise
* processAudio(packet:OGVPacket):Promise&lt;buffer:OGVAudioBuffer>
* flush():Promise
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
* stride: number
* clone() : OGVPlaneBuffer
 * create a duplicate of the instance with independent buffers

## OGVFrameBuffer
* format: OGVVideoFormat
* Y: OGVPlaneBuffer
* Cb: OGVPlaneBuffer
* Cr: OGVPlaneBuffer
* isDuplicate: Boolean
 * hint that frame may not need to be redrawn (used for Theora)
* clone(): OGVFrameBufffer
 * create a duplicate of the instance with independent buffers

## OGVVideoDecoder
* loadedMetadata: Boolean
* format: OGVVideoFormat|null
* init(): Promise
* processHeader(packet:OGVPacket):Promise
 * on last header packet, loadedMetadata will roll over to true and format will be filled out
* processFrame(packet:OGVPacket):Promise&lt;frame:OGVFrameBuffer>
 * question: is it safe to keep these around?
* flush():Promise
* close():void
