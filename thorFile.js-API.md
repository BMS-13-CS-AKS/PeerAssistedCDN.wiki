### `tfile = new thorFile()`

creates a new instance of thorfile object

### `tfile.getFromBlob(file, infoHash)`

takes `file` and `infohash` as arguments and reads the content of the file using FileReader API . If reading is successful then it sets additional fields such as file, type, complete, and size.

### `tfile.getFromInfo(metainfo)`

takes meta information as argument and create an Array Buffer and views according to `metainfo`. Also invokes calculateDetails() 

### `tfile.calculateDetails()`

calculates the details about the files which includes parameters such as piece length, number of pieces, default block size, number of blocks, and last piece and block length.

### `tfile.onCompletion()`

gets invoked  when files seeding is complete. 

### `tfile.createPiecesArray(value)`

rederives file information assuming file is complete

### `tfile.updateAvaibility(bitfield)`

update avaibility array based on `bitfield`

### `tfile.chooseRarestPiece()`

returns an array containing indices(starting and ending) of rarest piece

### `tfile.getBlocks(pieceIndex, blockIndex, numBlockReq)`

returns specific block from `pieceIndex`, `blockIndex`, and `numBlockReq`

### `tfile.setPiece(pieceIndex, blocks)

sets the piece index using `pieceIndex`, and `blocks`

### `tfile.checkPieceIntegrity(pieceIndex)`

checks the integrity of piece with of index `pieceIndex` using hashing