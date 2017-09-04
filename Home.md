# Object Storage Parquet sink operator proposal
# Goal
A new operator that supports parquet sink for Object Storage S3. is designed to work well with HTTP(S) REST services in asynchronous manner.

# Issues
* Current Object Storage toolkit doesn't support S3 Parquet Sink.
* Streaming pipelines as well as other streams applications are required to create Object Storage objects in Parquet format. 

# Functionality concepts
* The Parquet sink will allow Streaming Pipelines/Streams applications to reate parquet objects in a simple way.

* The operator will convert the Streams tuple to Parquet schema, handle the columenar formatting, handle the partitioning 

makes an HTTP(S) request for each tuple arriving on its input port.
* The request is placed on a queue(s) and the calling thread is released
* Each queue has a working thread that sends out the HTTP request with a callback to handle the response, keeping the input tuple data.
* When the response arrives, it will call the callback with the response parameters (including the input tuple data)
* The operator will provide an output section to allow output manipulations
```
param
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
