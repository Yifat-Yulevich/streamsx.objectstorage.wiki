# Object Storage Toolkit: Parquet storage format (sink) support proposal
# Goal
Provide parquet storage format support for Object Storage sink operator. 

# Issues
* Current Object Storage toolkit doesn't support Parquet objects creation in Object Storage.
* Streaming pipelines as well as other streams application are required to create Object Storage objects in Parquet format. 

# Functionality concepts

* The enhanced operator will utilize Parquet-mr in addition to hadoop fs to manage the objects on Object storage. All the connectors (Swift, AWS (s3a), COS) use local disk space to mange the object before closing and uploading it to object storage (in AWS (s3a) - it is possible to use in-memory buffer for that purpose).

* The enhanced operator will convert the Streams tuple to Parquet schema, handle the columnar formatting, and provide the support for Parquet partitioning 

* The initialized version will use flattened tuple schema only (nested tuples will be supported later)

* As Parquet sink will have to get a complete tuple the row version (non parquet) will provide either a single blob or string attribute (backwards compatibility) or have additional dataAttribute parameter that will specify the tuple's attribute name that contains the data to be written.

* The enhanced Object Storage sink will allow Streaming Pipelines/Streams applications to create parquet storage format objects in a simple way, using different rolling policies (size, time, number of tuples per object).

```
param (related to Parquet enhancements)
    // Specifies the storage format. Possible values are: raw/parquet. The default is raw, i.e. the data is stored in the same format as received. 
    storageFormat :"parquet";

    // The size in bytes of row group being buffered in memory. The default is 128M. 
    parquetBlockSize : 1024L * 1024L * 128L ;

    // Specify compression type. Supported compression formats are: SNAPPY,GZIP,LZO,UNCOMPRESSED (default)
    parquetCompression : "SNAPPY" ;

    //Dictionary page size when dictionary encoding is used (the dictionary page size works like the page size but for dictionary). 
    parquetDictPageSize : 1024L * 1024L ;

    // Specifies if parquet dictionary should be enabled 
    parquetEnableDict : true ;

    // Enable schema validation 
    parquetEnableSchemaValidation : true ;

    // Specifies the page size for compression. The default is 1M. 
    parquetPageSize : 1024L * 1024L;

    // Specifies parquet writer version. The default is version 1. 
    parquetWriterVersion :"v1";


```
For full parameters spec, please refer to SPLDOC at: https://ibm.box.com/s/ta8brdshd08lwyxa5gyggi914aijrh2x

The implementation (still in progress) is currently available at: https://github.ibm.com/APYASIC/streamsx.objectstorage/tree/parquetWriter