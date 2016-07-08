FLUXGhost bridges the communication between FLUXClient ( Python ) and FLUX Studio ( Javascript ).

### WebSocket Protocols

> #### Device control API
> 
> * [discover](websocket-discover) - Find devices (from LAN, cloud and USB)
> * [touch](websocket-touch) - Test if printer is available
> * [control](websocket-control) - General device control
> * [3dscan-control](websocket-3dscan-control) - 3D Scanning Task Control
> * [usb-config](websocket-usb-config) - Configuring device via USB

> #### Local API
> 
> * [bitmap-laser-parser](websocket-bitmap-laser-parser) - Convert bitmap to laser engraving G-Code
> * [svg-laser-parser](websocket-svg-laser-parser) - Convert svg to laser engraving G-Code
> * [3dscan-modeling](websocket-3dscan-modeling) - 3D Scanning API
> * [slicing](websocket-slicing) - 3D Slicing API for FDM
> * [pen-holder](websocket-pen-holder) - Pen holder controling
> * [fcode-reader](websocket-fcode-reader) - FCode Reader and Converter