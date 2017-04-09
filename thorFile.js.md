### `this.getFromBlob(file, infoHash)`

Function that takes file(blob) and infohash as arguments and reads the content of the blob using FileReader API . If reading is successful then it sets additional fields such as file, type, complete, and size.

### `this.getFromInfo(metainfo)`

Function that takes meta information as argument and create an Array Buffer and views according to metainfo. Also invokes calculateDetails() 

### `this.calculateDetails()`

Function that calculates the details about the files which includes parameters such as piece length, number of pieces, default block size, number of blocks, and last piece and block length.

### `this.onCompletion()`

Function that gets invoked  when files seeding is complete. 