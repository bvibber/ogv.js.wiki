# Device specs

* SoC: Apple A7
* CPU ISA: armv8
* CPU cores: 2
* OS: iOS 7.0.3
* Browser: Safari

# Browser features

* Uint8ClampedArray: yes
* Uint32Array view on top of CanvasImageData buffer: yes
* Web audio: yes (but must start audio from a user input event)
* WebGL: no
* Workers: yes (test me)
* Transferable: yes (test me)

# Status

Video decode performance is surprisingly good -- the 640x360 'Jarry' metro video hits the decode speed target and looks very pretty. Larger videos run too slow. 160p videos run pretty smoothly without disrupting audio much; sweet spot may be somewhere in the middle.

Have worked around the arm64 Vorbis audio decoding bug by upgrading to emscripten-fastcomp. Audio now plays since we set up audio in a playback handler, though the exact details may need munging.

Since everything runs on the UI thread right now, we're coming close to maxing out one of 2 available CPU cores.

Since WebGL is not available on iOS without jailbreaking, we have to keep doing colorspace conversion and drawing on the CPU.

Moving decoding to a Worker should split some of the work between the two available CPU cores.

# Testing

CPU usage can be measured by firing up Instruments from Xcode and reattaching it to the Safari process. Need to confirm this works smoothly and can report per-core info.

Safari web contents can be debugged remotely via Safari on a Mac; but like on OS X opening the debugger seems to disable the JIT and really slows down execution.
