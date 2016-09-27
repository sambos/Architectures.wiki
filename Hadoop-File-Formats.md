## Hadoop File Formats
Hadoop also supports following file formats. Following are main points when choosing one over the other.
* Avro
* Parquet

### Avro 
Avro is a row-based storage format for Hadoop.   
If your use case typically scans or retrieves all of the fields in a row in each query, Avro is usually the best choice.

### Parquet 
Parquet is a column-based storage format for Hadoop.   
If your dataset has many columns, and your use case typically involves working with a subset of those columns rather than entire records, Parquet is optimized for that kind of work.