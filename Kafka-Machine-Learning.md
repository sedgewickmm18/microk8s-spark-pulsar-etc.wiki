
I installed Strimzi, Kafka on ~~Steroids~~Kubernetes, on microk8s following the instructions laid out in [Strimzi's quickstart guide](https://strimzi.io/quickstarts/). This worked without any issues - wow !

The installation creates stateful sets for Kafka and Zookeeper, along with two Operators for strimzi and the entity. For my single node microk8s installation this means Kafka comes up with two pod for Kafka and Zookeeper, enough to get the ball rolling.