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

#### Feast as feature store 

Since Cassandra is notoriously hard to manage in a production environment, we looked for alternative columnar stores to implement a feature store. The following article [Building a Gigascale ML Feature Store with Redis, Binary Serialization, String Hashing, and Compression](https://doordash.engineering/2020/11/19/building-a-gigascale-ml-feature-store-with-redis/) makes a strong argument for Redis.

I also looked for integration with [kubeflow for model training](https://www.kubeflow.org/docs/external-add-ons/feature-store/getting-started/) and [Openshift support](https://docs.feast.dev/v/master/feast-on-kubernetes/getting-started/install-feast/ibm-cloud-iks-with-kustomize) and got attracted by [Feast](https://feast.dev) which is backed up by Redis.

This figure taken from the Feast web page summarizes the functionality

<img src=https://143p6r3s46y330wuikz3ok81-wpengine.netdna-ssl.com/wp-content/uploads/2021/04/feast-hero@2x_3.png heigth=50% width=50%/>

The Feast online feature store will be filled by Pulsar functions. Data can be passed through [Deequ](https://github.com/awslabs/deequ) to check for expected data types, not NULL or similar to ensure data quality.

Pulsar producer functions operate on the feature vectors taken from [Feast](https://feast.dev) to 

* run model inference and
* fill the historic feature store

#### ML without feature store - sliding windows

Sliding windows provide an alternative to feature stores with a one-to-one relationship between input/output topics and data sources. The Hands-On section [Pulsar ML with sliding windows](https://github.com/sedgewickmm18/microk8s-spark-pulsar-etc/wiki/Hands-On#pulsar-ml-functions-with-sliding-windows) describes an example.

A very good explanation of sliding windows is found in the blog entry[Event Processing Design Patterns with Pulsar Functions](https://www.splunk.com/en_us/blog/it/event-processing-design-patterns-with-pulsar-functions.html)

Actually the window is filled until the specified condition is met, for example when the function has received #window-length-count events, and then the process() methods gets control. This allows to collect enough data before computing an anomaly score over the entire window of timeseries data. The results of the anomaly scoring, window of time series data matching the length of the input window is returned to the output topic.


<img alt="pulsar sliding windows anomaly scoring" src="https://raw.githubusercontent.com/sedgewickmm18/microk8s-spark-pulsar-etc/main/images/SlidingWindowsPulsar.png" height=700 width=600 />

**Note** that there is a merging step required to reassemble the anomaly score segments to proper timeseries data.



#### Online Learning

For smaller number of input topics online learning provides an alternative. Packages like [Scikit-Multiflow](https://scikit-multiflow.github.io/) and its successor [River-ML](https://riverml.xyz/latest/user-guide/reading-data/) focus on online classification, regression and forecasting* while Yahoo's [Vowpal Wabbit](https://vowpalwabbit.org/) has been designed for reinforcement learning.

*Online forecasting with ARIMA models became popular in the last 10 years. See [Online ARIMA Algorithms for Time Series Prediction](https://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/view/12135/11816) and [Online Forecasting and Anomaly Detection Based on the ARIMA Model](https://doi.org/10.3390/app11073194)

For more background see also [Machine Learning for Data Streams with Practical Examples in MOA](https://book.moa.cms.waikato.ac.nz/contents.html/)

Pangio-com provided a couple of Pulsar functions, one of them with an online classification example, look for "Naive Bayes" in their [github repo](https://github.com/pandio-com/pulsar-python-functions).

I've tried Pangio-com's Naive Bayes example and finally got it working, details are found on the Hands On page [here](https://github.com/sedgewickmm18/microk8s-spark-pulsar-etc/wiki/Hands-On#pulsar-ml-functions)

**Online learning** easily allows to go with a limited amount to topics.

Here is how online and offline learning with Pulsar Functions might come together:

<img alt="pulsar ML" src="https://raw.githubusercontent.com/sedgewickmm18/microk8s-spark-pulsar-etc/main/images/PulsarOnlineLearning.png" height=70% width=70% />


*ToDo*: figure to explain how to save ~100 events in the context for anomaly detection. In this scenario we'd turn the context into a feature store for unsupervised, non-trainable learning.




