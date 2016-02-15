Welcome to the simple-nosql-cache wiki!

# A light weight data look up cache.


_Do you access data from  database frequently to achieve a business process?_

_Do you have a large file that you have to iterate and identify some records frequently?_

Try this nosql-data-cache and this will simplify the look up.

This API will help you to load and index the minimal data required to achieve a business process based on the look up queries.  

Once you done with the cache,release the cache.
 
## Purpose
 If yo have large data set to look up a specific data and do some processing with the data, use this cache.    
This cache will keep the data by indexing it based on the look up queries and will make your data look up simpler and faster. The data source can be a file, database or any other file system. 

## How fast is the data access?
  With 200K records in cache to look up all records with five look up queries, it took about 150 milli seconds.

## How to use it?
 * Include the following artifact in your project with the latest version. `com.github.ledwinson:nosql-data-cache`
 * Include package le.cache in your spring configuration @ComponentScan.  `basePackages = {"le.cache"}`
 * Now write an implementation for `le.cache.bis.services.DataSourceResolver<T>` this class loads your data and put it in a DTO of type T. If you load the data from a database using Entity class, then that class can be directly used here. If yo are loading data from a file system like a csv file or something, then create a DTO and put each record there. Remember that the DTO needs a unique identifier for each element. 
 * Now write an interface extending `le.cache.bis.services.Snapshot`. Declare your queries here to look up data. All queries must start with "findBy". 
 * Now you can simple use this cache to look up any data you want using the above queries, no need to iterate through the records again and again.
 