## Minimize maintenance costs

Minimizing changes to the core decoder libraries is key; we had basically no way to update Cortado with fixes to the decoder because everything was manually ported.

Keep the code outside the libraries small, and keep the platform-specific code small.

## Reducing code duplication

Could move more of the player logic from JS/AS to C, factoring out the streaming input, drawing, and audio and whatnot.

May even be able to do common GL code from C side for JS and Flash targets instead of duplicating that in WebGL and Stage3d.

## iOS native target

I've got an old experiment in [OgvKit](https://github.com/brion/OgvKit) which uses related old wrapper scripts to build a framework for iOS, and a partial app for playback. Maybe throw the two projects together, share the player logic or GL code (if C'ified), and produce an iOS native library framework that implements the player and decoder and exposes Obj-C interfaces for them.

Would be legally cleaner than trying to prune things out of VLCKit...

iOS player library would either have to implement its own controls or require the containing app to add them.
