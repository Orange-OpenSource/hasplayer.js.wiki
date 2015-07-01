### Release Notes v1.2.0 ## (2015/07/01)
* HLS support
* EME support refactoring with multiple versions support (taken from dash.js project)
* PlayReady to Widevine content protection conversion (requires coordination between PlayReady and Widevine licensers)
* Configuration mechanism for streaming and ABR controllers
* Enhanced errors handling
* Fallback mechanism for segment download failure 
* Optimized ABR rules
* Enhanced TTML subtitles support
* Configurable build process (protocol(s), EME support)
* And many bug corrections

### Release Notes v1.1.0
* Based on dash.js v1.2.0 (see dash.js release notes)
* Simplified BufferController with sequential segments downloading
* Optimized and simplified live edge searching
* TTML subtitles support
* Quality filtering functionnality
* Sample application (samples/DemoPlayer) with dynamic bandwidth chart

### Release Notes v1.0.0
* Based on dash.js v1.1.0 (see dash.js release notes)
* Smooth Streaming support (live and VOD)
* Automatic protocol detection (DASH vs MSS)
* PlayReady support with CustomData and licenser back URL
* Multi-languages audio support