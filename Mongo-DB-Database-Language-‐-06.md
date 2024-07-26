## Introduction To Cursors

Cursors in MongoDB are used to efficiently retrieve large result sets from queries. Providing control over the data retrieval process. MongoDB retrieves query results in batches using cursors. Cursors are a pointer to the result set on the server. Cursors are used to iterate through query results. 

### Cursors Methods

count() = db.products.find({price:{$gt:500}}).count();

limit() = db.products.find({price:{$gt:250}}).limit(5);

skip() = db.products.find({price:{$gt:500}}).limit(5).skip(2);

sort() = db.products.find({ price: { $gt: 1250 } }).sort({ price: 1 }).limit(3)

1 for ascending order sort -1 for descending order sort

## Cursor Methods (Caveats)

### Performance Implications

skip() can be inefficient for large offsets. Using sort() on large result sets may impact performance.

### Use With Caution

Be cautious when using limit() and skip() on large-scale collections. Consider using Indexing to optimize query performance

## Automatic Batching

MongoDB retrieves query results in batches once. The default batch size is usually 101 documents. This improves memory efficiency and network