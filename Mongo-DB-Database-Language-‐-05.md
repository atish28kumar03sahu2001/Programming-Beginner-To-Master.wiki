## Read Operation In MongoDB

1. Reading Documents In MongoDB

2. Comparison Operator

3. Logical Operators

4. Cursors In MongoDB

5. Elements Operators

### Finding Documents In MongoDB

`db.collection-name.find({key:value})`

`db.collection-name.findOne({key:value})`

### Importing JSON in MongoDB

**Syntax**

`mongoimport jsonfile.json -d database-name -c collection-name`

**Example**

1. For Normal JSON File. "You can give either filename.json or the pathname of the file where it is located."

`mongoimport product.json -d shop -c products`

2. For Array Of An Object Type JSON File

`mongoimport products.json -d shop -c products --jsonArray`

The above syntax `--jsonArray` accepts the import of data expressed with multiple mongoDB documents within a single JSON Array.

**_mongoimport and mongoexport are command-line utilities that are part of the MongoDB Database Tools. These tools are used for importing data into MongoDB(using mongoimport) and exporting data from mongoDB (using mongoexport)_**

### Export JSON File

`mongoexport -d database-name -c collection-name -o path-name`

path-name: give the path name so that the JSON file will be stored in that location of your system.

**_Limited to imports of 16 MB or smaller_**

## Comparison Operators

1. **$eq** = equal to operator

2. **$ne** = not equal to operator

3. **$gt** = greater than operator

4. **$gte** = greater than equal operator

5. **$lt** = less than operator

6. **$lte** = less than equal operator

7. **$in** = in operator

8. **$nin** = not in operator

### Syntax

`db.collection-name.find({'fieldname':{$operator: value}})`

### example

`db.product.find({'price';{$eq:100}})`

`db.category.find({'price':{$in:[249,129,39]}})`