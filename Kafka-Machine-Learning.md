#### Introduction

Kai Waehner discusses Kafka ML scenarios in his blog entry [Streaming Machine Learning with Kafka-native Model Deployment](https://www.kai-waehner.de/blog/2020/10/27/streaming-machine-learning-kafka-native-model-server-deployment-rpc-embedded-streams/)

He starts with the remote procedure call approach similar to the InvokeWatsonStudio function in Monitor.

<img src=https://www.kai-waehner.de/wp-content/uploads/2020/10/Kafka-Machine-Learning-with-Model-Server-and-HTTP-RPC-1024x498.png height=50% width=50%/>

<sub><sup>This and the following 2 figures are copyrighted by Kai Waehner</sup></sub>

proceeds to the embedded model, i.e. the model exists as binary module to be instantiated prior to prediction. This is very similar to Monitor regressors, like GBMRegressor: the model exists as BLOB in the database and is instantiated and evaluated on request.

<img src=https://www.kai-waehner.de/wp-content/uploads/2020/10/Kafka-Machine-Learning-with-Embedded-TensorFlow-Model-1024x659.png height=50% width=50%/>

Finally he proposes the synthesis of both approaches: model server and application use Kafka topics to communicate.

<img src=https://www.kai-waehner.de/wp-content/uploads/2020/10/Kafka-native-Machine-Learning-Model-Server-Seldon-1024x503.png  height=50% width=50%/>

Unsupervised, untrainable models like K-Means anomaly scoring are likely implemented "in line", i.e. as Kafka function.

#### Hands-On

##### Prep Work

I installed Strimzi, Kafka on ~~Steroids~~Kubernetes, on microk8s following the instructions laid out in [Strimzi's quickstart guide](https://strimzi.io/quickstarts/). This worked without any issues - wow !

The installation creates stateful sets for Kafka and Zookeeper, along with two Operators for strimzi and the entity. For my single node microk8s installation this means Kafka comes up with two pod for Kafka and Zookeeper, enough to get the ball rolling.

Installing [faust](https://faust.readthedocs.io/en/latest/introduction.html) requires a fast persistency layer, like rocksdb. Since you need python bindings just follow the instructions in [rocksdb guide](https://python-rocksdb.readthedocs.io/en/latest/installation.html) and install librocksdb-dev. On Ubuntu this amounts to `sudo apt install librocksdb-dev`

**And*** this fails with
```
    rocksdb/_rocksdb.cpp:54079:22: warning: ‘void PyEval_InitThreads()’ is deprecated [-Wdeprecated-declarations]
    54079 |   PyEval_InitThreads();
          |                      ^
```
maybe because I'm penalized for using python 3.9.

Fortunately `pip3 install faust[redis]` works flawlessly.

