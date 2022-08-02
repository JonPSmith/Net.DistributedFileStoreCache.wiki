There is a maximum size defined in the FileStore cache options and if adding a new cache entry that takes it over that maximum size, then that new entry won't be added. This is the approach used by distributed caches that have a maximum size, but does mean you might loose some important data so you need to know what to do. This document gives you information on how to work out the maximum size, and more especially ways to reduce the size of a cache entry.

Topics:

- [Why is there a maximum size?](#Why-is-there-a-maximum-size)


## Why is there a maximum size?

The FileStore cache create temporary a `byte[]` buffer to read in the information. Even though this buffer is released after each read we don't the buffer too big. Also we know that the bigger the cache gets, then the slower the `Set` / `Remove` takes - see the [Performance figures](https://github.com/JonPSmith/Net.DistributedFileStoreCache/blob/main/README.md#performance-figures) in the README file.

_NOTE: I did try using streaming, but that only works for async calls so I dismiss that approach._ 

## How can I make the json smaller?

- If you are using the `String` version and using Ascii characters, then its already at the smallest versions.
- If you are using the `byte[]` versions, then a character that `Encoding.UTF8.GetBytes` doesn't turn into an Ascii, then each byte will take up 6 bytes. So `Set("test", new byte[] { 1, 2, 3 }, null)` would become `{"test":"\u0001\u0002\u0003"}}`. There isn't anything you can do about that.

The ones you can improve are: 

- When using the `String` version and your key or value include Unicode characters. By default a Unicode would take up 6 bytes
- When using the `Class` version the characters like {, etc. 
 

## What maximum size do I need?

The first thing to say is that the default the `MaxBytesInJsonCacheFile` property in the FileStore cache options is set to 10_000 bytes, and that works with performance test with 1,000 cache values, but wasn't enough for 10,000 cache values. So that that's a good start. 






