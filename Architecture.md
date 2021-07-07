### Introduction

On the way to an architecture for a scalable IoT data pipeline we focus on two central components:

* a message queue to ingest data
* a stream processing framework

Both components need to work together in 3 major scenarios:

1. Stream mode to process event data in near real time. The operations range from basic arithmetics to complex event processing and model inference, for example to detect anomalies in stream data
2. Batch mode to train models
3. Direct data access mode to render graphs based on historic event data

While there are numerous Open Source message queue frameworks to choose from Apache Kafka has become the de-facto standard. However, tiered storage support over the S3 API using Apache jCloud, is a major differentiator, see also [pulsar tiered storage overview](https://pulsar.apache.org/docs/en/tiered-storage-overview/). After offloading data can be queried with Pulsar SQL so historic data for UI and model training can be access through Pulsar.

(Reference](https://digitalis.io/blog/technology/apache-kafka-vs-apache-pulsar/)

For a longer discussion, please see also the following master thesis [A COMPARISON OF DATAINGESTION PLATFORMS INREAL-TIME STREAM PROCESSING PIPELINES](https://www.diva-portal.org/smash/get/diva2:1440436/FULLTEXT01.pdf)

### Pulsar

<img alt="dashboard example" src="https://raw.githubusercontent.com/sedgewickmm18/microk8s-spark-pulsar-etc/main/images/UnifiedStreamBatch.png" height=400 width=600 />

[Slideshare: How Orange Financial combat financial frauds over 50M transactions a day using Apache Pulsar](https://www.slideshare.net/streamnative/how-orange-financial-combat-financial-frauds-over-50m-transactions-a-day-using-apache-pulsar-176284080)

See also the following [preview book](https://f.hubspotusercontent00.net/hubfs/6585952/OReilly%20Book%20Mastering%20Apache%20Pulsar%20-%20Cloud%20Native%20Event%20Streaming%20at%20Scale.pdf)

