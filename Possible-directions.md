## Minimize maintenance costs

Minimizing changes to the core decoder libraries is key; we had basically no way to update Cortado with fixes to the decoder because everything was manually ported.

Keep the code outside the libraries small, and keep the platform-specific code small.

Todos:
 - see about removing the tweaks to the config scripts
 - see about upstreaming that theora function signature fix

## Reducing code duplication

Could move more of the player logic from JS/AS to C, factoring out the streaming input, drawing, and audio and whatnot.

May even be able to do common GL code from C side for JS and Flash targets instead of duplicating that in WebGL and Stage3d.

Todos:
 - separate out AudioFeeder and StreamFile in AS code
 - try the C version of YCbCr conversion on JS
 - clean up the existing C code logic
 - try a C version of the full player logic on JS
 - try a C version of the full player logic on AS
 - try a C version of the GL frame sink

## iOS native target

I've got an old experiment in [OgvKit](https://github.com/brion/OgvKit) which uses related old wrapper scripts to build a framework for iOS, and a partial app for playback. Maybe throw the two projects together, share the player logic or GL code (if C'ified), and produce an iOS native library framework that implements the player and decoder and exposes Obj-C interfaces for them.

Would be legally cleaner than trying to prune things out of VLCKit...

iOS player library would either have to implement its own controls or require the containing app to add them.

Todos:
 - try copying over the library build scripts from OgvKit
 - try an Obj-C native-side interface to back the C code
 - slap a sample app together using it
