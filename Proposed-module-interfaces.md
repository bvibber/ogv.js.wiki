# Value types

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

* frame: OGVSize
 * size of the raw YUV frames
 * merge old frameWidth/frameHeight
* crop: OGVRect
 * visible area, in frameSize units
 * merge old picX, picY, picWidth, picHeight
* display: OGVSize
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

## OGVFrameBuffer
* format: OGVVideoFormat
* Y: OGVPlaneBuffer
* Cb: OGVPlaneBuffer
* Cr: OGVPlaneBuffer
* isDuplicate: Boolean
 * hint that frame may not need to be redrawn (used for Theora)

## OGVAudioFormat

* channels: number
* rate: number

## OGVAudioBuffer

* Array&lt;Float32Array>

## OGVPacket

* data: ArrayBuffer
* timestamp: number
 * clarify whether this is start timestamp or end timestamp?
 * may want both
* isHeader: boolean
* isKey: boolean
* trackId: number

## OGVTrackInfo
* trackId: number
* type:string
 * "audio", "video"
* codec:string
 * "theora", "v8", "vorbis", "opus", etc

todo: add metadata info?

# Classes

## OGVPacketQueue

* length:number
* peek():OGVPacket
 * returns the next available packet without removing it from the queue
 * throws if no packets available
* next():OGVPacket
 * returns the next available packet and removes it from the queue
 * throws if no packets available
* push(packet:OGVPacket)

## OGVPacketReader

High-level wrapper for demuxer interface, with packet queues for active tracks.

* demuxer: OGVDemuxer
* audio:OGVDemuxerTrack|null
 * merge old hasAudio/audioReady/audioCodec/audioTimestamp/dequeueAudioPacket()
* video:OGVDemuxerTrack|null
 * merge old hasVideo/frameReady/videoCodec/frameTimestamp/keyframeTimestamp/dequeueVideoPacket()
* processing:boolean
* seekable:boolean
* init():Promise
* close()

## OGVDemuxer

Low-level demuxer interface for format support to implement.

* loadedMetadata: Boolean
* duration: number
* tracks: Array&lt;OGVTrackInfo>
* onpacket: function(event:Event)|null
* processing:boolean
* seekable:boolean
* init():Promise
* process(data:ArrayBuffer):Promise&lt;more:boolean>
 * accept input data and send any demuxed packets out via the 'packet' event
 * specify the 'more' response better, maybe replace it
* getKeypointOffset(timeSeconds:number):Promise&lt;byteOffset:number>
* flush():Promise
* close()


## OGVAudioDecoder

* loadedMetadata : Boolean
* format: OGVAudioFormat|null
* init(): Promise
* processHeader(packet:OGVPacket):Promise
* processAudio(packet:OGVPacket):Promise&lt;buffer:OGVAudioBuffer>
* flush():Promise
* close():void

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
