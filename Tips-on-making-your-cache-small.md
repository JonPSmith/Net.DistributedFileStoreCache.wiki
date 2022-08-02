You know that the bigger the cache is the slower it takes to update the cache. If your is only going to have small number of cache entries and your cache values are small , then you don't need to read this. The default cache size is 10,000 bytes, and that size works with performance test with 1,000 cache values, but wasn't enough for 10,000 cache values. So that that's a good start. 

But if you use byte[] versions, Unicode characters, or the FileStore `Class` version then its worth skimming this article. 

Topics:

- [Why is there a maximum size?](#Why-is-there-a-maximum-size)

## Why is there a maximum size?

The FileStore cache creates temporary a `byte[]` buffer to read in the information. Even though this buffer is released after each read we don't the buffer too big. Also we know that the bigger the cache gets, then the slower the `Set` / `Remove` takes - see the [Performance figures](https://github.com/JonPSmith/Net.DistributedFileStoreCache/blob/main/README.md#performance-figures) in the README file.

So the FileStore cache options includes a `MaxBytesInJsonCacheFile` parameter in the FileStore options, with a default value of 10,000. This sets the maximum size of the json cache file and the internal buffer in the code. **Any attempt to add another cache value that makes the file goes over `MaxBytesInJsonCacheFile` level will be lost!**, which is the normal way that cache sizes are applied.

_NOTE: I did try using streaming which doesn't need a buffer, but that only works for async calls. That could cause problems between the different sync and async approaches (and it wasn't any quicker) so I took it out._ 

## How can I make the json smaller?

It turns out ??????????????????????????????????????????????????

- If you are using the `String` version and using ASCII characters, then its already at the smallest versions.
- If you are using the `byte[]` versions, then a character that `Encoding.UTF8.GetBytes` doesn't turn into an Ascii, then each byte will take up 6 bytes. So `Set("test", new byte[] { 1, 2, 3 }, null)` would become `{"test":"\u0001\u0002\u0003"}}`. There isn't anything you can do about that.

The ones you can improve are: 

- When using the `String` version and your key or value include Unicode characters. By default a Unicode would take up 6 bytes
- When using the `Class` version the characters like {, etc. 
 

## How do I work out to the correct maximum size?








