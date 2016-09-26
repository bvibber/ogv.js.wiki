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

## OGVInputStream

Replacement interface for StreamFile; an instance is passed into the demuxer instead of shoving data into the demuxer from the outside. If feeding data is desired, create a suitable OGVInputStream wrapper for your buffers!

* seekable: boolean - true if stream can be seeked
* eof: boolean - true if reached end of file
* offset: number - current byte offset of reader
* length: number - byte length of file, or NaN for unknown
* bytesAvailable: number - count of available buffered bytes that can be read synchronously from the current position
* processing: boolean - true if currently waiting on an async operation
* read(nbytes):Promise&lt;ArrayBuffer> - wait until eof or nbytes are available and return next data
* readSync(nbytes):ArrayBuffer - read up to nbytes from buffer and return immediately
* seek(offset):Promise - seek to the target offset from the beginning of the file, if seekable
* abort(): abort any ongoing network activity

## OGVDemuxer

Low-level demuxer interface for format support to implement.

* loaded: boolean - true if headers obtained
* duration: number - duration in seconds if known, or NaN if unknown, or +Infinity if livestream
* tracks: Array&lt;OGVTrackInfo>
* processing: boolean - true if currently waiting on an async operation
* seekable: boolean - true if the data stream should be seekable *and* the underlying input stream is seekable
* init(OGVInputStream):Promise
* demux(): Promise&lt;Array&lt;OGVPacket>>
* seek(targetTime): Promise&lt:actualTime:number>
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
