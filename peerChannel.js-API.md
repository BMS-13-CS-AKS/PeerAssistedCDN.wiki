### `var pc = new peerChannel(peerName, signal, configuration)`

creates a new instance of peer channel object with name `peerName`, signalling information `signal` and additional configuration `configuration`

### `pc.offerConnection()`

creates a new connection, data channel and sends the offer

### `pc.acceptAnswer(answer)`

sets remote description as `answer`

### `pc.acceptConnection(offer)`

crates new connection, accepts data channel, sets remote description as `offer` and sends answer back

### `pc.remoteIceCandidate(candidate)`

sets remote ice candidate as `candidate`

## Private Functions

### `createNewConnection()`

creates new webrtc connection using RTCPeerConnection

### `sendOffer()`

sends offer to signaling server

### `createDataChannel()`

creates a data channel to transfer files

### `acceptDataChannel()`

accepts data channel