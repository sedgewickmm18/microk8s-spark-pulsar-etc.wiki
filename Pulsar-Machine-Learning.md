### Pulsar Machine Learning

<img alt="pulsar analytics" src="https://raw.githubusercontent.com/sedgewickmm18/microk8s-spark-pulsar-etc/main/images/PulsarML.png" height=400 width=600 />

From Manning's MEAP [Apache Pulsar in Action](https://livebook.manning.com/book/pulsar-in-action/chapter-11/v-8/34)

#### ML Requirements

Our main focus lies on regression, forecasting as a special case of regression with time-lagged features and anomaly detection. Furthermore we have to deal a high number of individual data points. Imagine a building management system with many temperature, humidity and light sensors:

In this case model inference has to be independently run for each data point for anomaly detection or small groups of data points for multivariate regression. Regardless of whether our goal is a forecast or anomaly detection, we need a couple of sensor readings, a short term history, to do it.

While Pulsar is state aware and supports windowing Pulsar functions operate on a topic. Identifying a data point, for example a temperature sensor, with a topic would result in thousands of topics. While Pulsar supports it it is ineffective. Furthermore sensors might be installed or uninstalled and we don't want to add or remove topics whenever that happens.

Hence we need to isolate data contribution, resp. feature engineering, from inference. 

#### Isolating feature production and consumption: Feature stores

According to this [article](https://community.ibm.com/community/user/datascience/blogs/chan-naseeb1/2020/04/21/feature-store-data-and-ai-accelerator) feature stores are repositories that allows teams to share, discover, and use a highly curated set of features for their machine learning problems. They isolate data preparation from modeling, training and inference 

<img src=https://higherlogicdownload.s3.amazonaws.com/IMWUC/UploadedImages/ca859994-ee6d-4c45-886f-f691e5c0a082/Typical_Ml_Workflow-2.png height=50% width=50%>

A list of feature stores has been compiled [here](https://www.featurestore.org/), an example built on Cassandra is described [here](https://medium.com/data-for-ai/building-a-feature-store-4a2dffee17fe). A longer blog about what feature stores are good for can be found [here](https://www.tecton.ai/blog/what-is-a-feature-store/)

The following figure shows how consumers, mostly model training and inference, and data produces interact with the feature store
<img src=https://eugeneyan.com/assets/gojek-feast.jpg height=40% width=40%>

from Eugene Yan's article [Feature Stores - A Hierarchy of Needs](https://eugeneyan.com/writing/feature-stores/)

#### Cassandra as feature store 

Departing from [this example built on Cassandra](https://medium.com/data-for-ai/building-a-feature-store-4a2dffee17fe)

we should implement a light-weight online feature store and use Pulsar functions to 

* run model inference
* fill the historic feature store

<img src=https://miro.medium.com/max/421/1*f7-GzksCIRdEzyTsBdrBxA.png>


#### Trying to get a basic linear regression in place

