There was a requirement to cache the data for a specific period of time. I have used a NoSQL database SQLite to cache the data. Cache Handler service is added to control when to clear cache and when to return the data from the cache.

This project only contains the logic/code related to storing the cache data into NoSQL database. This cache store implements the contract "ICacheStorage". We can easily change the cache method by creating a new kind of implementation.

## NoSqlDatabaseCacheStorage
This class implements following methods by implementing the contract ICacheStorage

* `ICacheStorage.GetData(string cacheKey)`
Get the cache data for the cache key

* `ICacheStorage.SaveDate(string data, string cacheKey = "")`
Save the data into cache storage for the cache key

* `Initialize()`
Initialize the cache storage. In this case if NoSQL database does not exists, it is created and initialized with the table schema

* `ClearData(string cacheKey)`
Clears the cached data from the cache storage
