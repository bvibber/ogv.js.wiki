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

## OGVFrameBuffer

-> extends YUVFrame

* timestamp: number

## OGVAudioFormat

* channels: number
* rate: number

## AudioBuffer

outsourced to audio-feeder package

* Array&lt;Float32Array>

## OGVAudioBuffer

Wrapper for raw audio data to potentially allow discontinuous audio tracks, changing audio formats and other fun things.

* data: AudioBuffer
* format: OGVAudioFormat
* timestamp: number
 * start time in seconds

## OGVPacket

An encoded data packet, as retrieved from a demuxer and as sent into a decoder.

* data: ArrayBuffer
* timestamp: number
 * use start timestamp, not Ogg-style end timestamp
* header: boolean
 * true if this is a header packet
* keyframe: boolean
 * true if this is a valid start point for decoding
* trackId: number

## OGVTrackInfo
* trackId: number
* type:string
 * "audio", "video", "other"
* codec:string
 * "theora", "v8", "vorbis", "opus", etc
* headers: Array&lt;OGVPacket>
 * any necessary header packets from start of stream
 * for Ogg this may be just the BOS packet
 * for WebM this is the 'codec private data', for instance the 3 blobs for Vorbis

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

High-level wrapper for demuxer interface, with packet queues for active tracks. See details on OGVDemuxer for everything but audio/video.

* audio:OGVPacketQueue|null
 * merge old hasAudio/audioReady/audioCodec/audioTimestamp/dequeueAudioPacket()
* video:OGVPacketQueue|null
 * merge old hasVideo/frameReady/videoCodec/frameTimestamp/keyframeTimestamp/dequeueVideoPacket()
* tracks:Array&lt;OGVTrackInfo>
* seekable:boolean
* loaded:boolean
* init(demuxer:OGVDemuxer):Promise
* demux():Promise
 * like OGVDemuxer.demux() except it appends packets to the audio or video packet queue
* demuxing:boolean
* seek(targetTime:number):Promise&lt;actualTime:number>
* seeking:boolean
* close()

## OGVInputStream

Abstraction for a readable, optionally seekable, buffered byte input stream that can be read asynchronously. An instance is passed into the demuxer instead of shoving data into the demuxer from the outside. If feeding data is desired, create a suitable OGVInputStream wrapper for your buffers!

Things like network setup and details of buffering are done outside this interface; the demuxers need to be able to work with MSE analogues and can't assume direct net access.

* seekable: boolean
 * true if underlying stream can be seeked
* eof: boolean
 * true if reached end of file
 * may change state during read() or seek()
* offset: number
 * current byte offset of reader
* length: number
 * total byte length of file/buffer, or -1 for unknown
* bytesAvailable: number
 * count of available buffered bytes that can be read synchronously from the current position
 * may be 0!
* expect(nbytes): Promise
 * wait until at least nbytes are available in the buffer or eof
 * invalid if seeking or expecting
* expecting: boolean
 * true if an expect operation is in progress
* read(nbytes): ArrayBuffer
 * read up to nbytes from buffer and return immediately
 * if less than nbytes are available due to eof or limited buffer, will return fewer -- even 0
 * may change offset, eof state
* seek(offset): Promise
 * seek to the target offset from the beginning of the file, if seekable
 * may change offset, eof state
 * if any expect() or seek() calls are in progress, this will abort them and reject their promises.
* seeking: boolean
 * true if a seek operation is in progress
* close()
 * close resources and cancel all operations

## OGVDemuxer

Low-level demuxer interface for format support plugins to implement. Each OGVDemuxer is given control of an underlying OGVInputStream and can read and seek on it as necessary. Beware that not all input streams are seekable; they may represent live streams that cannot be seeked on, or an append-only series of buffers as with Media Source Extensions.

* loaded: boolean
 * true once init() succeeds and metadata is loaded
* duration: number
 * duration in seconds if known, or NaN if unknown, or +Infinity if livestream
* tracks: Array&lt;OGVTrackInfo>
 * list of available tracks and their metadata
* seekable: boolean
 * true if the data stream looks seekable *and* the underlying input stream is seekable
* eof: boolean
 * true if at end of data stream
 * may change state from init() or nextPacket() calls
* init(OGVInputStream):Promise
 * read enough metadata on the stream to determine which tracks are available and read their header packets.
 * invalid if loaded
 * loaded, duration, tracks, seekable will be filled out on success
* demux(): Promise&lt;OGVPacket|null>
 * demux until next packet or end of stream
 * packet may be from any track
 * if end of input stream reached, return null and set eof
 * invalid if already demuxing or seeking
* demuxing: boolean
 * true if a demuxing operation is in progress
* seek(targetTime): Promise&lt:actualTime:number>
 * seek to a keyframe point at or before the target time
 * (higher-level code will be responsible for further decoding to an exact time)
 * invalid if not loaded
 * invalid if not seekable
 * cancels any prior demux(), seek() calls, rejecting their promises. (The underlying demuxer is free to load as much data as it wants though, for instance to finish loading partially-loaded index cues before going on to complete the target seek)
 * unset eof if necessary!
* seeking: boolean
 * true if a seek operation is in progress
* close()
 * free any resources, terminate any threads
 * cancels any prior init(), demux(), seek() calls


## OGVAudioDecoder

* loaded: boolean
* format: OGVAudioFormat|null
* init(trackInfo:OGVTrackInfo): Promise
 * invalid if loaded
 * if using a background thread, this is the time to launch it
 * loaded, format will be filled out after successful completion
 * initial header packets provided by the demuxer in trackInfo.headers
* decode(packet:OGVPacket):Promise&lt;buffer:OGVAudioBuffer|null>
 * decode a packet into a frame asynchronously
 * invalid if not loaded
 * headers may return null instead of a buffer...
 * headers may occur in the middle of a stream in cases such as Ogg chaining! this should reinitialize the decoder.
 * calls may be stacked/pipelined!
* flush():Promise
 * clear state and prepare for a seek or other reset
 * invalid if not loaded
 * cancels any prior decode(), flush() calls
* close():void
 * free any resources, terminate any threads
 * cancels any prior init(), decode(), flush() calls

## OGVVideoDecoder
* loaded: boolean
* format: YUVFormat|null
* init(trackInfo:OGVTrackInfo): Promise
 * invalid if loaded
 * if using a background thread, this is the time to launch it
 * loaded, format will be filled out after successful completion
 * initial header packets provided by the demuxer in trackInfo.headers
* decode(packet:OGVPacket):Promise&lt;frame:OGVFrameBuffer|null>
 * decode a packet into a frame asynchronously
 * invalid if not loaded
 * headers and duplicate frames may return null instead of a frame...
 * headers may occur in the middle of a stream in cases such as Ogg chaining! this should reinitialize the decoder.
 * headers may update the format property... so may regular packets, for instance for VP8 and VP9 frame size may change.
 * calls may be stacked/pipelined!
* flush():Promise
 * clear state and prepare for a seek or other reset
 * invalid if not loaded
 * cancels any prior decode(), flush() calls
* close():void
 * free any resources, terminate any threads
 * cancels any prior init(), decode(), flush() calls
