# Technical Vision

## 1. Introduce Bulk API which will allow persisting multiple products at the same time.
### 1.a Support detection of products that haven't changed
### 1.b Support partial update

## 2. Batch split all set of products into batches and send the batches to the queue. Process Batches in parallel.
## 3. Have Import as a wrapper around Bulk API

## 1. Introduce Separate Bulk API Endpoints

There were multiple proposals to introduce Queue for the Product import, both from Balance Internet and ComWrap. The purpose of the queue might be completely opposite:
- parallelize products save operation, when multiple workers will be reading products from the queue. The problem with such approach
- guarantee only one product save a time

Support of the queue is necessary, for scalability, because allows to process requests asynchronously and allows to regulate a number of the workers which processing the product. However, having Magento support for the Message Queue working on top of the service contracts, the support of the queue is a secondary task relating to the Bulk API endpoint.

Bulk API should solve following problems:
- have an API which accepts multiple products to be persisted a time
- internal implementation of the Bulk API should guarantee that the products which are coming into Bulk API are persisted without deadlocks.
- an implementation might do performance optimization of the Bulk API persistence but moreover, it should be backward compatible with current customizations around persistence operations.
- It should be possible to execute multiple Bulk API requests in parallel

Interfaces will consist of the List of entities persist with some metadata information. Metadata can contain things like the id of the global operation or id of an individual batch of entities.

```
namespace Magento\Catalog\Api\Data;
interface ProductBulk
{
    /**
     * @return \Magento\Catalog\Api\Data\Product[]
     */
    public function getProducts();

    /**
     * @return String UUID of bulk
     */
    public function getBulkId();

    /**
     * @return String UUID of bulk group to link bulk messages to bigger operation
     */
    public function getGroupId();
}

namespace Magento\Catalog\Api;
interface ProductBulk
{
    public function save(ProductBulk $productsBulkRequest);
}
```

Bulk API endpoints should be introduced separately for every entity which is persisted in bulk.

### 2. Incremental Import

Support for incremental import should address the problem of the third-party systems which persists multiple entities without checking did they really change. Every entity which is persisted should have hash generated for the data. When persistence operation starts, it will load the entity from the database and calculate the hash on key data which is imported. In case if the hash is not changed, an entity should be skipped from the persistence.

### 3. Partial Updates

Additionally, instead of sending the whole entity if only one field changed, Bulk API can support partial update to the entity. In this case 

### Bulk API Queue

Will be built on top of Bulk API and will map bulk api messages to the queues and consumers. Optionally can introduce interfaces to track butches of entities and data synchronization process

### Import/Export on Top of Bulk API

Additionally, the Bulk API can serve
Pros:
- solve the whole bunch of inconsistencies between import/export and current APIS
Cons:
- Bulk API performance might be worse in comparison to importing export