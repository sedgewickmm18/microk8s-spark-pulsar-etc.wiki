#### Introduction

Kai Wähner discusses Kafka ML scenarios in his blog entry [Streaming Machine Learning with Kafka-native Model Deployment](https://www.kai-waehner.de/blog/2020/10/27/streaming-machine-learning-kafka-native-model-server-deployment-rpc-embedded-streams/)

Basically

<img src=https://www.kai-waehner.de/wp-content/uploads/2020/10/Kafka-Machine-Learning-with-Model-Server-and-HTTP-RPC-1024x498.png height=50% width=50%/>

#### Hands-On

##### Prep Work

I installed Strimzi, Kafka on ~~Steroids~~Kubernetes, on microk8s following the instructions laid out in [Strimzi's quickstart guide](https://strimzi.io/quickstarts/). This worked without any issues - wow !

The installation creates stateful sets for Kafka and Zookeeper, along with two Operators for strimzi and the entity. For my single node microk8s installation this means Kafka comes up with two pod for Kafka and Zookeeper, enough to get the ball rolling.