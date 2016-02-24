Welcome to the simple-nosql-cache wiki!

Java version: JDK 7 or above.

       <dependency>
        <groupId>com.github.ledwinson</groupId>
        <artifactId>nosql-data-cache</artifactId>
        <version>1.0.0</version>
    </dependency>


# A light weight data look up cache.

_Process Criteria queries faster, in milliseconds_

_Do you access data from  database frequently to achieve a business process?_

_Did you try fine tuning your databae/jpql many times and still code is not faster?_

_Do you have a large file that you have to iterate and identify some records frequently?_

Try this nosql-data-cache and this will simplify the look up.

This API will help you to load and index the minimal data required to achieve a business process based on the look up queries.  

Once you done with the cache,release the cache.

### Why should I use this? Why can't I leverage from existing cache technologies?
  This API addresses a special use case. Normally the cache APIs works by caching the results of a particular query after loading the results for the first time from database. We don't want to make this queries once the business processing is started. In our case, we load the entire data initially and make the queries to this in memory cache instead to database.
 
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
 
### As an example here I am loading data from a CSV file convert it to member obejcts and trying to look up members based on the queries defined in test snapshot.

### Step1 Inject the cache dependency.

    `@Autowired`
    `private CacheService<Membership, TestSnapshot, Long> cacheService;`
    
    Here Membership is the entity [or DTO] for my data, TestSnapshot is the interface with look up queries and Long is the data type of primary key. Note that here I loaded data from CSV file and there is no primary key associated with it, so a Long field is created [memberId] and just incremented the numbers.
    
###  Load the complete data required to do the look up.

        `final PrimaryKeyType<Long> keyType = new PrimaryKeyType<Long>(Long.class, "memberId", Membership.class);`
        `final int hundred = 100;`
        `cacheService.cache(new SampleDataSource(hundred ), false, keyType , TestSnapshot.class);`
        
        Note that if you have very large set of data, you can do this when the user logged in to your system in a different thread.
        SampleDataSource is the implementation of DataSourceResolver<T> interface that can read a file [or database] and create a collection of membership objects. 
    
### Once the data is loaded the snapshot can be obtained. You can call this method any time, this is a blocking call.
`final TestSnapshot snapshot = cacheService.getSnapshot();`

### That's all, now look up your specific data,
`final Membership memberFromCache = snapshot.findByMemberNumberAndTfn(1234, 10);`

 //release snapshot after done with it.
 `snapshot.release();`

### TestSnapshot interface

`import java.util.Date;`
`import java.util.List;`

`import le.cache.bis.services.Snapshot;`
`import le.cache.bis.services.impl.data.Membership;`
`import le.cache.util.Property;`
`public interface TestSnapshot extends Snapshot {`

    // TI am sure there is pnly one record for this query and employee is an entity liked with membership entity.
    `Membership findByMemberNumberAndTfnAndDob(@Property("memberNumber") String memberNumber, `
            `@Property("superFundGenEmprId") String tfn, @Property(value = "dob", on = "employee") Date dob);`

    
    `Membership findByMemberNumberAndTfnForEmployer(@Property("memberNumber") String memberNumber,  @Property("superFundGenEmprId") String tfn);`
    
    //expecting multiple results.
    `List<Membership> findByMemberNumberAndTfnForEmployerForDuplicates(@Property("memberNumber") String memberNumber,  @Property("superFundGenEmprId") String tfn);`
`}`


## SampleDataResolver Class

`public class SampleDataSource implements DataSourceResolver<Membership>{`
    `private final int size;`
    
    `public SampleDataSource(int size) {`
        `this.size = size;`
    `}`
        
    `@Override`
    `public Collection<Membership> load() {`
        `return getTestData();`
    `}`
    
    `private Collection<Membership> getTestData() {`
        `final List<Membership> members = csvUtil.getmembers();`
         return members;
    `}`
    `}`