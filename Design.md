# Technical Vision

1. Introduce Bulk API which will allow persisting multiple products at the same time.
1.a Support detection of products that haven't changed
1.b Support partial update
2. Batch split all set of products into batches and send the batches to the queue. Process Batches in parallel.
3. Have Import as a wrapper around Bulk API

### 1. Introduction of Bulk API

TBD

### 2. Detecting Products that do not need to be changed

TBD

### 3. Partial Updates

TBD

### Queue for Parallelization

TBD

### Connection to Import/Export

TBD