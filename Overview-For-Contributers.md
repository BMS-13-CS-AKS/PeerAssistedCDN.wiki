There are three main areas of our project:

- Identifying the static content in our page
- Download the content
- Displaying the content

I felt we should concentrate,in the beginning ,on the downloading area and then once we have made sufficient progress we can start working on the others in parallel.

## The Road So Far

### Identification

Like I said earlier I haven't started working on this.

### Downloading 

My efforts have ,so far, been focused on this section.

I have made the following prototypes:

peerChannel - This is an object prototype.It allows us to easily create a connection with another peer.All we have to do is give it a connection to the signaling server and tell it the ID of the user to connect.It will then take care of the rest of the connection establishment.

thorFile - while downloading/seeding the data we will have to store the file someway.We store the file in an ArrayBuffer object.The thorFile object is an abstraction over this ArrayBuffer object that allows us set bytes,get bytes or to check if we already have a piece and so on.

thor - This guy is the heart of everything.He will create a connection to the signaling/tracker server and he will decide which peers to connect to.He will store the list of all peerChannel objects corresponding to the connected peers.Also he will tell each peerChannel how to behave(follow some rules).A list of all files that our client is seeding/downloading is maintained by him also.This will be structure of thorFiles.Basically he IS our p2p client.If we want to download a file we just have to pass him the details and he should let us know once its downloaded.

Before diving into this area we must have a firm grasp on:

- [webRTC](https://github.com/BMS-13-CS-AKS/PeerAssistedCDN/blob/master/site/webRTC.md)
- [ArrayBuffer Object and views](http://www.javascripture.com/ArrayBuffer)
- [Blobs](https://developer.mozilla.org/en/docs/Web/API/Blob)

We will also need to design the signaling server.I have laid out the requirements of this server here.
[ST server](https://github.com/BMS-13-CS-AKS/PeerAssistedCDN/wiki/Signaling-Tracker(ST)-Server)

### Displaying the content

I have looked into this area and it seems pretty straightforward to me.Check out the following links to get an idea of how we can approach this:
- [For video/audio](https://developer.mozilla.org/en-US/docs/Web/API/MediaSource)
- [For images](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readAsDataURL)