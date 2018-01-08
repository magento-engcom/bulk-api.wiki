As a Magento Developer, I would like to make WebAPI calls asynchronously so that my integrations don't have to wait for my requests to get processed to complete when it's not necessary. 

In the product update context, this means that I can invoke single or bulk product APIs and get an immediate response that my request was accepted, and I'm offered a separate [status reporting API](https://github.com/magento-engcom/bulk-api/issues/3) to check on the progress of my requests by ID. 
Before Message Queue interfaces are moved to CE, this functionality will only be available in Commerce and not Open Source. 


### Asynchronous Endpoints

The role of asynchronous endpoint is to intercept the message to the Web API and write it to the message queue together with identifying information, such as UUID of operation.

Asynchronous endpoints will be one per operation.

Example:
```
POST /async/V1/poducts
PUT /async/V1/poducts
DELETE /async/V1/products
```

It will allow to accept both one entity and an array of entities.

Configuration:
```XML
<route url="/async/V1/products" method="POST">
    <item topic="products.created" />
</route>

OR

<route url="/async/V1/products" method="POST">
    <input topic="products.created" />
</route>
```


Endpoint will be mapped to the topic configured in configuration.xml:
```
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Communication/etc/communication.xsd">
    <topic name="catalog.product.create" schema="Magento\Catalog\Api\ProductRepositoryInterface::save"></topic>
</config>
```


All operations are executed in the context of store

It will return
```
HTTP/1.1 202 Accepted
Location: /bulk/status/12345

[
   {
      "id": "1213",
      "status": "accepted"
   },
   {
     "id": "1213",
     "status": "in_progress"
  },
  {
    "id": "1213",
    "status": "processed"
  }    
]

```


Questions:
- Should async bulk request be POST only, or PUT and DELETE also needed?
- Should we support different operations as a part of one API request?
- Can we have one endpoint for all requests
- Should the request support Swagger schema?
- Should we support more than one entity to be written
- Can we use AMQP instead


The url prefix of the REST request will indicate that the request need to be processed asynchronously
There will be separate async endpoints for every type of the REST requests

- V1/async/customers POST

### Async Requirement
- Service Contracts
```
interface Products {
 
    public save()

}
```


### Response

```
interface AsyncStatus {

   // status of async operatiuon
   public getStatus();

   // statuses for entities: (uuid, status)
   public getEntityStatuses();
}
```

### Swagger Schema
Swagger schema generator should be updated in order to reflect the asynchronous response of the async endpoint

### Status of asynchronous request

Request
```
GET /bulk/status/12345
```

Response
```
[
   {
      "id": "1213",
      "status": "accepted"
   },
   {
     "id": "1213",
     "status": "in_progress"
  },
  {
    "id": "1213",
    "status": "processed"
  }    
]
```

### Writing of the input data to the 
re-use Asynchronous Operations interfaces

`\Magento\AsynchronousOperations\Model\BulkManagement::scheduleBulk`

Writes bulk data to the database and to the queue


### AMQP feature parity

Same functionality should be available by writing the messages to the RabbitMQ via AMQP protocol.

Multiple messages can be sent to the queue, processor can be bootstraped to process them.
What features are missing in comparisoon to Bulk Wev API/


### References

http://restcookbook.com/Resources/asynchroneous-operations/

Acceptance Criteria
- User can call product bulk update web API asynchronously
- Code Generation for Async responses should be possible via types schema

 