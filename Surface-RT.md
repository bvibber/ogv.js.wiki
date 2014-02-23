# Device specs

* SoC: Nvidia Tegra 3
* CPU ISA: armv7
* CPU cores: 4, max 1.30 GHz
* OS: Windows RT 8.1
* Browser: Internet Explorer 11

# Browser features

* Uint8ClampedArray: no
* Uint32Array view on top of CanvasImageData buffer: no
* Web audio: no (uses Flash fallback)
* WebGL: yes (test me)
* Workers: yes (test me)
* Transferable: yes BUT does not work for ArrayBuffer!

# Status

Currently everything runs on the UI thread and maxes out one of 4 CPU cores with unacceptable performance. Colorspace conversion and drawing are slowed down by the limited old CanvasPixelArray interface, which on other browsers is replaced by Uint8ClampedArray which integrates with Arraybuffer.

Moving colorspace conversion and drawing to WebGL should significantly reduce total CPU usage.

Moving decoding to a worker should help distribute CPU usage between cores slightly better. Full multi-core decoding would make much better use of the CPU cores but may not be feasible in the emscripten model.

Audio output via Flash shim is working, but currently audio-only files are choppier than they should be because we don't have reporting back from the Flash side of how close to empty the buffers are, so we decode everything too quickly and buffer it up.

# Testing

CPU usage can be measured by firing up 'Task Manager' on the Windows RT desktop. Note that the F12 Developer Tools are only available in the desktop version of Internet Explorer.
