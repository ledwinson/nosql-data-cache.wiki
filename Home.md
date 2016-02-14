Welcome to the simple-nosql-cache wiki!

# A light weight data look up cache.
 
## Purpose
 If yo have large data set to look up a specific data and do some processing with the data, use this cache.    
This cache will keep the data by indexing it based on the look up queries and will make your data look up simpler and faster. The data source can be a file, database or any other file system. 

## How to use it?
 * Include the following artifact in your project with the latest version.
                _<dependency>  _
			_<groupId>com.github.ledwinson</groupId>  _
			_<artifactId>nosql-data-cache</artifactId>  _
			_<version>1.0.0</version>  _
		_</dependency>_
 * Now write an implementation for `le.cache.bis.services.DataSourceResolver`
 * 