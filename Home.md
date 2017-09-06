# Object Storage Toolkit: Parquet storage format (sink) support proposal
# Goal
Provide parquet storage format support for Object Storage sink operator. 

# Issues
* Current Object Storage toolkit doesn't support Parquet Sink.
* Streaming pipelines as well as other streams applications are required to create Object Storage objects in Parquet format. 

# Functionality concepts

* The enhanced operator will utilize Parquet-mr in addition to hadoop fs to manage the objects on Object storage. All the connectors (swift, AWS (s3a), COS) use local disk space to mange the object before closing and uploading it to object storage (in AWS (s3a) - it is possible to use memory buffer for that purpose.

* The enhanced operator will convert the Streams tuple to Parquet schema, handle the columnar formatting, provide the support for Parquet partitioning 

* The enhanced Object Storage sink will allow Streaming Pipelines/Streams applications to create parquet storage format objects in a simple way.

```
param (related to Parquet enhancements)
    url : "http://httpbin.org/" + action ;
    // url can be any expression (action is an attribute of an input tuple)
    method : GET ;
    //valid methods are GET, POST, PUT, DELETE, HEAD
    body : '{"key" : "value"}' ;
    // body should be aligned with content type 
    headers : '{"Connection" : "close"}' ;
    // HTTP request header key values
    contentType : json ;
    // the proposed types are: json, xml, urlencoded,html, plain (text) 
    timeout : 10.0;
    // set an overall timeout for HTTP requests
