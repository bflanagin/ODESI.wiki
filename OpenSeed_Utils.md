Functions that are designed to help developers but don't fit in other libraries. 

The image functions are best used when speed is of the essence. With the lower resolutions being much more portable and palatable when only snapshots will do. 

* **image_store(url)**: Image store takes the original file and creates three versions of the file. Low-res(1024x<height>),Mid-res(2048x<height>),High-res(4096x<height>). These files will be stored on the server and can be accessed by others using the image_get function. 

* **image_get(url,size)**: Returns the url of the image in question. Adding the size of the image will dictate what version will be sent. 

