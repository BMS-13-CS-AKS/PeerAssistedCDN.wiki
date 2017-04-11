### `rsan = new rickySan(address, enable_server, progress)`

This function has been implemented as an onLoad function, which inherently makes this our main client-side function in the script embedded into the webpage by the developer. 
Considering that rickySan is the foremost function to be called by the browser, its importance lies in executing the following integral operations:

1. Fetching page_hash: page_hash is custom variable created to identify a webpage. rickSanchez fetches this page_hash on startup.

2. Calls findImgTags().

### `rsan.findImgTags()`

Function fetches all the image elements from the webpage.

3. Fetching data-src elements: 'data-src' is a custom attribute for the html <img> tag created to override the existing 'src' attribute in order for our script to identify static image elements present in the webpage. rickySan fetches these 'data-src'elements one by one, following which it calls the ajaxReq() function. 

### `rsan.ajaxReq(fileName1, imelem)`

This function extracts the filename from the data-src element and requests the server for its respective metainfo using the XMLHttPRequest() function. Upon reception of metainfo of a file, ajaxReq() creates a dictionary with the image tag element corresponds to the 'key' and the respective metainfo for the static file referenced in the element corresponds to the 'value'. Finally, the onComplete() function is called.

### `rsan.onComplete()`

Requests thor.js to download respective file.