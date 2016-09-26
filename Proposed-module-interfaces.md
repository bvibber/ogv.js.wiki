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

## OGVFrameBuffer extends YUVFrame

* timestamp: number

## OGVAudioFormat

* channels: number
* rate: number

## AudioBuffer

outsourced to audio-feeder package

* Array&lt;Float32Array>

## OGVAudioBuffer

Wrapper for raw audio data to allow discontinuous audio tracks.

* data: AudioBuffer
* timestamp: number - in seconds

## OGVPacket

* data: ArrayBuffer
* timestamp: number
 * use start timestamp, not end timestamp
* header: boolean - true if this is a header packet
* keyframe: boolean - true if this is a valid start point for decoding
* trackId: number

## OGVTrackInfo
* trackId: number
* type:string
 * "audio", "video"
* codec:string
 * "theora", "v8", "vorbis", "opus", etc
* headers:Array&lt;OGVPacket>
 * any header packets needed for initialization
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

Replacement interface for StreamFile; an instance is passed into the demuxer instead of shoving data into the demuxer from the outside. If feeding data is desired, create a suitable OGVInputStream wrapper for your buffers! Things like network setup are done outside this interface; the demuxers need to be able to work with MSE analogues and can't assume direct net access.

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
* eof: boolean - true if at end of data stream
* duration: number - duration in seconds if known, or NaN if unknown, or +Infinity if livestream
* tracks: Array&lt;OGVTrackInfo>
* processing: boolean - true if currently waiting on an async operation
* seekable: boolean - true if the data stream should be seekable *and* the underlying input stream is seekable
* init(OGVInputStream):Promise
 * loaded, duration, tracks, seekable will be filled out on success
* nextPacket(): Promise&lt;OGVPacket> - demux until next packet
* seek(targetTime): Promise&lt:actualTime:number>
* flush():Promise
* close()


## OGVAudioDecoder

* loaded: boolean
* format: OGVAudioFormat|null
* init(trackInfo:OGVTrackInfo): Promise
 * header packets provided by the demuxer in the OGVTrackInfo
 * loaded and format will be filled out after successful completion
* decode(packet:OGVPacket):Promise&lt;buffer:OGVAudioBuffer>
* flush():Promise
* close():void

## OGVVideoDecoder
* loaded: boolean
* format: YUVFormat|null
* init(trackInfo:OGVTrackInfo)Promise
 * header packets provided by the demuxer in the OGVTrackInfo
 * loaded and format will be filled out after successful completion
* decode(packet:OGVPacket):Promise&lt;frame:OGVFrameBuffer>
 * decode a packet into a frame asynchronously
* flush():Promise - clear state and prepare for a seek or other reset
* close():void
