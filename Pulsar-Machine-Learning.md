### Pulsar Machine Learning

<img alt="pulsar analytics" src="https://raw.githubusercontent.com/sedgewickmm18/microk8s-spark-pulsar-etc/main/images/PulsarML.png" height=400 width=600 />

From Manning's MEAP [Apache Pulsar in Action](https://livebook.manning.com/book/pulsar-in-action/chapter-11/v-8/34)

#### ML Requirements

Our main focus lies on regression, forecasting as a special case of regression with time-lagged features and anomaly detection. Furthermore we have to deal a high number of individual data points. Imagine a building management system with many temperature, humidity and light sensors:

In this case model inference has to be independently run for each data point for anomaly detection or small groups of data points for multivariate regression. Regardless of whether our goal is a forecast or anomaly detection, we need a couple of sensor readings, a short term history, to do it.

While Pulsar is state aware and supports windowing Pulsar functions operate on a topic. Identifying a data point, for example a temperature sensor, with a topic would result in thousands of topics. While Pulsar supports it it is ineffective. Furthermore sensors might be installed or uninstalled and we don't want to add or remove topics whenever that happens.

Hence we need to isolate data contribution, resp. feature engineering, from inference. 



#### Feature stores

Feature stores are 


#### Trying to get a basic linear regression in place

