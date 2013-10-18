# Device specs

* SoC: Nvidia Tegra 3
* CPU ISA: armv7
* CPU cores: 4, max 1.30 GHz
* OS: Windows RT 8.1
* Browser: Internet Explorer 11

# Browser features

* Uint8ClampedArray: no
* Uint32Array view on top of CanvasImageData buffer: no
* Web audio: no (consider Flash fallback)
* WebGL: yes (test me)
* Workers: yes (test me)
* Transferable: yes (test me)

Currently everything runs on the UI thread and maxes out one of 4 CPU cores with unacceptable performance. Moving colorspace conversion and drawing to WebGL, and decoding to a Worker, should help distribute work better.

Full multi-core decoding would make better use of the CPUs but may not be feasible in the emscripten model.

# Testing

CPU usage can be measured by firing up 'Task Manager' on the Windows RT desktop. Note that the F12 Developer Tools are only available in the desktop version of Internet Explorer.
