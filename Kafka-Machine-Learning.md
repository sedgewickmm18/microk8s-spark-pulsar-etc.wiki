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

Make sure you have microk8s installed and the following add-ons enabled:   (From the output of `microk8s status`)

```
microk8s is running
high-availability: no
  datastore master nodes: 127.0.0.1:19001
  datastore standby nodes: none
addons:
  enabled:
    dashboard            # The Kubernetes dashboard
    dns                  # CoreDNS
    ha-cluster           # Configure high availability on the current node
    helm                 # Helm 2 - the package manager for Kubernetes
    host-access          # Allow Pods connecting to Host services smoothly
    ingress              # Ingress controller for external access
    metrics-server       # K8s Metrics Server for API access to service metrics
    registry             # Private image registry exposed on localhost:32000
    storage              # Storage class; allocates storage from host directory
  disabled:
...
```

I installed Strimzi, Kafka on ~~Steroids~~Kubernetes, on microk8s following the instructions laid out in [Strimzi's quickstart guide](https://strimzi.io/quickstarts/). This worked without any issues - wow !

The installation creates stateful sets for Kafka and Zookeeper, along with two Operators for strimzi and the entity. For my single node microk8s installation this means Kafka comes up with two pod for Kafka and Zookeeper, enough to get the ball rolling.

Now make sure we can reach the Kafka broker from our host. 

**Caveat**: All IP addresses are just examples from my installation.

1. Assign a cluster IP to the broker (you don't need that if you call Kafka from another pod)

Save the broker service config in `broker.yaml` with

```
microk8s kubectl -n kafka get svc my-cluster-kafka-brokers -o yaml > broker.yaml
```

Edit this file so that an external cluster IP is assigned - following this context snippet example:

```
  publishNotReadyAddresses: true
  selector:
    strimzi.io/cluster: my-cluster
    strimzi.io/kind: Kafka
    strimzi.io/name: my-cluster-kafka
  clusterIP: 10.152.183.176
  clusterIPs:
    - 10.152.183.176
  type: ClusterIP
  sessionAffinity: None
```

2. **Delete** the broker service with 

```
microk8s kubectl -n kafka delete svc my-cluster-kafka-brokers
```

and recreate it with

```
microk8s kubectl -n kafka -f apply <your file>
```

3. Finally add the line
```
10.152.183.176  my-cluster-kafka-0.my-cluster-kafka-brokers.kafka.svc
```

to the /etc/hosts file on your workstation.

##### Installing Faust

Installing [faust](https://faust.readthedocs.io/en/latest/introduction.html) requires a fast persistency layer, like rocksdb. Since you need python bindings just follow the instructions in [rocksdb guide](https://python-rocksdb.readthedocs.io/en/latest/installation.html) and install librocksdb-dev. On Ubuntu this amounts to `sudo apt install librocksdb-dev`

**And*** this fails with
```
    rocksdb/_rocksdb.cpp:54079:22: warning: ‘void PyEval_InitThreads()’ is deprecated [-Wdeprecated-declarations]
    54079 |   PyEval_InitThreads();
          |                      ^
```
maybe because I'm penalized for using python 3.9.

Fortunately `pip3 install faust[redis]` works flawlessly.

##### Trying the first Faust app

First pip install the names module, `pip install names`.

Copy the following code into a file called faust_test.py

```
import names
import faust

class Greeting(faust.Record):
    from_name: str
    to_name: str

app = faust.App('hello-app', broker='kafka://10.152.183.177:9092')  ### REPLACE with your Kafka cluster IP
topic = app.topic('my-topic', value_type=Greeting)

@app.agent(topic)
async def hello(greetings):
    async for greeting in greetings:
        print(f'Hello from {greeting.from_name} to {greeting.to_name}')

@app.timer(interval=1.0)
async def example_sender(app):
    name = names.get_full_name(gender='female')
    await hello.send(    
        value=Greeting(from_name=name, to_name='you'),
    )
```

then run 

```
faust -A faust_test worker -l info
```

#### Real stuff

Starting with the medium article [Basic stream processing using Kafka and Faust](https://abhishekbose550.medium.com/basic-stream-processing-using-kafka-and-faust-7de07ed0ea77)

The scenario is made of a kafka producer sending JSON encoded messages like `{hitCount: hits=93, timestamp=1632411178.8660731, userId='16'}`
with random "hit" number between 10 and 99 and a random user id between 15 and 20. The Kafka streaming application will receive these JSON documents, i.e hits per userId, fromc its input topic `hit_count`, will cumulate hits per userid and send the cumulated sum to its output topic `count_topic`.
The streaming application will then receive the cumulated data from `count_topic` and display it on the console.

Both components are implemented as separate asynchronous functions running in different thread.

Here the source (author: Abhishek Bose, https://github.com/AbhishekBose), included for better readability:

```
import faust


app = faust.App('hit_counter',broker="kafka://10.152.183.177:9092")

class hitCount(faust.Record,validation=True):
    hits: int
    timestamp: float
    userId: str


hit_topic = app.topic("hit_count",value_type=hitCount)
count_topic = app.topic('count_topic', internal=True, partitions=1, value_type=hitCount)

hits_table = app.Table('hitCount', default=int)
count_table = app.Table("major-count",key_type=str,value_type=int,partitions=1,default=int)

# first thread: receive hit count, cumulate and send it to output topic every 20th time.
@app.agent(hit_topic)
async def count_hits(counts):
    async for count in counts:
        print(f"Data received is {count}")
        if count.hits > 20:
            await count_topic.send(value=count)


# second thread: receive and display cumulated hits per userid
@app.agent(count_topic)
async def increment_count(counts):
    async for count in counts:
        print(f"Count in internal topic is {count}")
        count_table[str(count.userId)]+=1
        print(f'{str(count.userId)} has now been seen {count_table[str(count.userId)]} times')
```

The streaming application is started with `faust -A hit_counter worker --web-port 6067 -l info`. If stopped and restarted it repopulates the table from the Kafka changelog.

We could extend this approach to implement per asset windowing, then send the "windowed" timeseries data to the analytics function.
