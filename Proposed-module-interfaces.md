# Value types

## YUVFormat

-> outsourced to [yuv-buffer](https://github.com/brion/yuv-buffer) module:

* width, height
* chromaWidth, chromaHeight <- replaces old hdev/vdec
* cropLeft, cropTop, cropWidth, cropHeight <- replaces old picX, etc
* displayWidth, displayHeight

## YUVPlane

-> outsourced to [yuv-buffer](https://github.com/brion/yuv-buffer) module:

* bytes: UInt8Array
* stride: number

## YUVFrame

-> outsourced to [yuv-buffer](https://github.com/brion/yuv-buffer) module:

* format: YUVFormat
* y: YUVPlane
* u: YUVPlane
* v: YUVPlane
 * replace old bytesY, strideY, etc
* isDuplicate: Boolean
 * hint that frame may not need to be redrawn (used for Theora)
 * dunno about this one, not specced in yuv-buffer yet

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
* audio:OGVPacketQueue|null
 * merge old hasAudio/audioReady/audioCodec/audioTimestamp/dequeueAudioPacket()
* video:OGVPacketQueue|null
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
