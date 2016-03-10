### Placeholder for New Architecture concepts and some POC works

### Lambda architecture
[What is Lambda Architecture](https://youtu.be/fPlgoTLJh38)

Three components   
* `Speed Layer`  - new data is ingested into this layer (via Spark Streaming or other interfaces) where its processed for prediction using MLIB (this layer uses ML Model produced from Batch Layer)
* `Batch Layer`   - all data is ingested into this layer, batch processing is applied, Machine learning model is built, which is fed to Speed layer for predication
* `Service Layer`  - for querying or taking action on data produced by speed and batch layers.

![Lambda Architecture](http://www.indix.com/wp-content/uploads/2014/08/lambda_architecture_at_indix.png)   

Its kind of named Lambda (&lambda;) as its following two paths from Data.

### Machine Learning   

Machine Learning with Vowpal Wabbit - a great online learner

