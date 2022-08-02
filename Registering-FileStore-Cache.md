The FileStore cache library contains an extension method called `AddDistributedFileStoreCache` which will register the FileStore cache version you want to use as a service. It also sets up / find the FileStore cache file name and location using your environment information, which is simpler (and cheaper) compared to using a distributed cache that uses a database. The code below shows how to register the FileStore cache `String` version in an ASP.NET Core’s Program startup.

```c#
builder.Services.AddDistributedFileStoreCache (options =>
    {
        options.WhichInterface = String;
    }, builder.Environment);
```

_NOTE: If you aren't using ASP.NET Core, then see the alternative way to register at the end of this article._

## Possible extra options

The [`DistributedFileStoreCacheOptions`](https://github.com/JonPSmith/Net.DistributedFileStoreCache/blob/main/Net.DistributedFileStoreCache/DistributedFileStoreCacheOptions.cs) has many options, most of which you don't need to change but might be handy in certain situations. All the [`DistributedFileStoreCacheOptions`](https://github.com/JonPSmith/Net.DistributedFileStoreCache/blob/main/Net.DistributedFileStoreCache/DistributedFileStoreCacheOptions.cs) properties have comments so I only detail the options that you might need.

### `WhichVersion`: default `String`

This defined what type of FileStore cache service you want to register, as shown in the code at the start of the page. There are four versions and each register an interface.  

_NOTE: See the [Home page](https://github.com/JonPSmith/Net.DistributedFileStoreCache/wiki#the-four-distributed-cache-versions) for a description of each version._

| Version name | Value type | Registered interface |
| -- | -- | -- |
| `String` | string | `IDistributedFileStoreCacheString` |
| `Class` | string + class | `IDistributedFileStoreCacheClass` |
| `Bytes` | byte[] | `IDistributedFileStoreCacheBytes` |
| IDistributedCache | byte[] | `IDistributedCache` | 

### `MaxBytesInJsonCacheFile`: default 10,000

This sets the maximum size of the json cache file and the internal buffer in the code. **Any attempt to add another cache value that makes the file goes over `MaxBytesInJsonCacheFile` level will be lost!** This is the 