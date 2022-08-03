The primary FileStore distributed cache version is known as `String` because the value part of the cache entry of type `string`. The [` DistributedFileStoreCacheString](https://github.com/JonPSmith/Net.DistributedFileStoreCache/blob/main/Net.DistributedFileStoreCache/DistributedFileStoreCacheString.cs) is used by all the other FileStore cache version because the cache is stored as a json string.

The `String` FileStore cache provides a similar set of methods that the `IDistributedCache` interface with the following differences:

- The value type is `string`, while the `IDistributedCache` interface has a value type of `byte[]`
- It adds some extra features (see later)
- It does not supports IDistributedCache’s [SlidingExpiration](https://stackoverflow.com/questions/13637856/net-caching-how-does-sliding-expiration-work) feature for performance reasons.

The set of methods available in the `String` FileStore cache version are:

### Standard `IDistributedCache` methods

| Type | Method names |
| --- | ---- |
| Read a cache entry | Get(string key) / GetAsync(string key) |
| Create/Update a cache entry | Set(string key, string value,...) / SetAsync(string key, string value,...)
| Delete a cache entry | Remove(string key) / RemoveAsync(string key, ...)

_NOTE: That the `String` FileStore cache version doesn't contain the Refresh / RefreshAsync methods._ 

### Extra FileStore cache methods

| Type | Method names |
| --- | ---- |
| Get ALL cache entries | GetAllKeyValues / GetAllKeyValuesAsync(...) |
| Remove all cache values | ClearAll |

## Example of using the FileStore cache `String` version 

Once you have registered the FileStore cache (see [[[Registering FileStore Cache]]) setting the `WhichVersion` to `FileStoreCacheVersions.String` then the `String` service is registered against the `IDistributedFileStoreCacheString` interface as a singleton. This example shows two methods from `String` FileStore distributed cache.

```c#
public class HomeController : Controller
{
    private readonly IDistributedOptionsCacheString _fsCache;

    public HomeController(IDistributedOptionsCacheString optionsCache)
    {
        _fsCache = optionsCache;
    }

    //This uses GetAllKeyValues to obtain a dictionary containing all the cache values
    public IActionResult Index()
    {
        var allKeyValues = _fsCache.GetAllKeyValues();
        foreach (var key in allKeyValues.Keys)
        {
            logs.Add($"Key = {key}, Value = {allKeyValues[key]}");
        }

        return View(logs);
    }

    //This displays a page where the user provides a key for the cache entry
    public IActionResult AddCache() 
    {
        return View(); 
    }
 
    //This adds / updates the cache value with the DateTime.Now as a  
    //sortabledate/time string for the cache entry known by the provided key 
    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult AddCache(string key) 
    {
        _fsCache.Set(key, DateTime.Now.ToString("s"), null);
        return RedirectToAction("Index");
    }
}
```

## Set with 