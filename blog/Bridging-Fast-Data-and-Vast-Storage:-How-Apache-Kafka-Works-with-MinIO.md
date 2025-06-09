





![](https://image.automq.com/wiki/blog/apache-kafka-minio-integration-streaming-object-storage/1.png)

![](https://image.automq.com/wiki/blog/apache-kafka-minio-integration-streaming-object-storage/2.png)

![](https://image.automq.com/wiki/blog/apache-kafka-minio-integration-streaming-object-storage/3.png)



## **Overview** 

Apache Kafka has become the backbone for real-time event streaming, enabling businesses to process vast amounts of data on the fly. MinIO, on the other hand, offers a high-performance, S3-compatible object storage solution that excels in storing large volumes of unstructured data. Integrating these two powerful technologies allows organizations to build robust, scalable, and cost-effective data pipelines. This blog post explores how Kafka can be effectively integrated with MinIO, covering the mechanisms, best practices, and common challenges.


## **Understanding the Core Components** 

Before diving into the integration, let's briefly touch upon Kafka and MinIO.

### **Apache Kafka** 

Apache Kafka is a distributed event streaming platform capable of handling trillions of events a day. Its core components include \[1\]:

- **Brokers:**  Servers that form a Kafka cluster, storing data.

- **Topics:**  Categories or feeds to which records \(messages) are published.

- **Partitions:**  Topics are divided into partitions, allowing for parallelism and scalability.

- **Producers:**  Client applications that publish records to Kafka topics.

- **Consumers:**  Client applications that subscribe to topics and process the published records.

- **Kafka Connect:**  A framework for reliably streaming data between Kafka and other systems, such as databases, search indexes, and object storage like MinIO \[2\].





### **MinIO** 

MinIO is an open-source, high-performance object storage server compatible with the Amazon S3 API \[3\]. It's designed for private cloud infrastructure and is well-suited for storing large quantities of data, including backups, archives, and data lakes. Key features include scalability, data redundancy through erasure coding, and robust security mechanisms \[4\].






## **Why Integrate Kafka with MinIO?** 

Integrating Kafka with MinIO addresses several important use cases:

- **Long-Term Data Archival and Retention:**  Kafka brokers typically retain data for a limited period due to storage costs and performance considerations. MinIO provides a cost-effective solution for long-term archival of Kafka messages, ensuring data durability and compliance with retention policies.

- **Building Data Lakes:**  Data streamed through Kafka can be landed in MinIO, creating a raw data lake. This data can then be processed by various analytics engines \(like Apache Spark) for batch processing, machine learning model training, and ad-hoc querying \[5\].

- **Cost-Effective Tiered Storage:**  MinIO can serve as a cheaper storage tier for older Kafka data, freeing up more expensive storage on Kafka brokers while keeping the data accessible.

- **Backup and Disaster Recovery:**  Offloading Kafka data to MinIO provides a reliable backup mechanism.

- **Decoupling Stream Processing from Batch Analytics:**  Kafka handles real-time streams, while MinIO stores the data for subsequent batch analysis, allowing each system to perform optimally.


## **The Primary Integration Mechanism: Kafka Connect and S3 Sink Connectors** 

The most common and recommended way to integrate Kafka with MinIO is by using Kafka Connect along with an S3-compatible sink connector.

### **Kafka Connect Framework** 

Kafka Connect is a JVM-based service that runs as a separate cluster from Kafka brokers. It operates with:

- **Connectors:**  Plugins that manage data transfer. Source connectors ingest data from external systems into Kafka, while sink connectors export data from Kafka to external systems.

- **Tasks:**  Connectors are broken down into one or more tasks that run in parallel to move the data.

- **Converters:**  Handle the serialization and deserialization of data between Kafka Connect's internal format and the format required by the source/sink system.

- **Transforms:**  Allow for simple message modifications en route.

### **S3 Sink Connectors** 

Several S3 sink connectors are available that can write data from Kafka topics to S3-compatible object storage like MinIO. These connectors typically offer a rich set of features:

- **MinIO Specific Configuration:**

    - **Endpoint URL:**  You'll need to configure the connector with MinIO's service endpoint \(e.g., using parameters like  ``` store.url ```  or a specific S3 endpoint override property) \[6\].

    - **Path-Style Access:**  MinIO often requires path-style S3 access, which usually needs to be enabled in the connector's configuration \(e.g.,  ``` s3.path.style.access.enabled=true ``` ).

    - **Credentials:**  Authentication is typically handled by providing MinIO access keys and secret keys through the connector's properties or standard AWS SDK credential provider chains.

- **Data Formats:**  Connectors support writing data in various formats, including:

    - **Apache Avro:**  A compact binary format that supports schema evolution. Often used with a Schema Registry.

    - **Apache Parquet:**  A columnar storage format optimized for analytics. Also supports schema evolution and is often used with a Schema Registry.

    - **JSON:**  A human-readable text format. Can be schema-less or used with JSON Schema.

    - **CSV \(Comma Separated Values):**  Simple text-based format.

    - **Byte Array:**  Writes raw bytes without conversion, useful for pre-serialized data.

- **Compression:**  To save storage space and improve I/O, connectors support compression codecs like Gzip, Snappy, Zstandard, etc., depending on the chosen data format \(e.g.,  ``` parquet.codec ``` ,  ``` avro.codec ``` ).

- **Partitioning in MinIO:**  How data from Kafka topics and partitions is organized into objects and prefixes \(directories) in MinIO is crucial. S3 sink connectors provide partitioners:

    - **Default Partitioner:**  Typically mirrors Kafka's partitioning \(e.g.,  ``` topics/<TOPIC_NAME>/partition=<KAFKA_PARTITION_NUMBER>/... ``` ).

    - **Time-Based Partitioner:**  Organizes data by time \(e.g., year, month, day, hour) based on message timestamps or wall-clock time. This is very common for data lake scenarios \(e.g.,  ``` path.format='year'=YYYY/'month'=MM/'day'=dd/'hour'=HH ``` ). Parameters like  ``` locale ```  and  ``` timezone ```  are important here \[6\].

    - **Field-Based Partitioner:**  Partitions data based on the value of one or more fields within the Kafka message. These partitioners help organize data in a way that's efficient for querying with tools that understand Hive-style partitioning.

- **Flush Behavior:**  Connectors batch messages before writing them to MinIO. Configuration parameters control this:

    - ``` flush.size ``` : Number of records after which to flush data.

    - ``` rotate.interval.ms ```  or  ``` rotate.schedule.interval.ms ``` : Maximum time interval after which to flush data, even if  ``` flush.size ```  isn't met. Tuning these is key to managing the small file problem.

- **Schema Management and Evolution:**  When using formats like Avro or Parquet, integrating with a Schema Registry service is essential. The S3 sink connector \(along with Kafka Connect's converters) will retrieve schemas from the registry to serialize data correctly. Key settings include  ``` key.converter.schema.registry.url ```  and  ``` value.converter.schema.registry.url ```  \[6\]. Proper schema compatibility settings \(e.g.,  ``` BACKWARD ``` ,  ``` FORWARD ``` ,  ``` FULL ``` ) in the Schema Registry are crucial for handling schema evolution without breaking downstream consumers or the sink connector \[7\]. Issues can arise if schemas evolve in non-compatible ways, such as  ``` SchemaProjectorException ```  if a field used by a partitioner is removed \[8\].

- **Exactly-Once Semantics \(EOS):**  Achieving EOS when writing to S3-compatible storage like MinIO is challenging because S3 object writes are typically atomic, but there's no native multi-object transactionality in the same way as in databases. Some S3 sink connectors provide EOS guarantees under specific conditions \[6, 9\]:

    - **Deterministic Partitioning:**  The connector must be able to determine the exact S3 object path for a given Kafka record, even across retries or task restarts. This often means using deterministic partitioners and avoiding settings like  ``` rotate.schedule.interval.ms ```  which can break determinism if based on wall-clock time across different tasks/restarts.

    - **Atomic Uploads:**  Connectors often write to temporary locations and then atomically move/rename to the final destination, or rely on S3's multipart upload capabilities to ensure individual objects are written correctly.

    - **Failure Handling:**  Connectors are designed to handle task failures and restarts idempotently, ensuring records are not duplicated or lost in MinIO.


## **Alternative Integration Approaches** 

While Kafka Connect is the primary method, other approaches exist:

### **Kafka Native Tiered Storage \(KIP-405)** 

KIP-405 introduced an official API in Kafka for tiered storage, allowing brokers to offload older log segments to external storage systems like S3-compatible object stores \[10\]. This is different from Kafka Connect, as it's a broker-level feature.

- **How it works:**  Log segments are copied to the remote tier \(e.g., MinIO) and can be read back by consumers as if they were still on local broker disk \(with some latency implications).

- **MinIO as a Backend:**  MinIO can serve as the S3-compatible backend for KIP-405 if a suitable remote storage manager plugin is used that supports generic S3 endpoints, path-style access, and credentials. Some open-source plugins are designed for this.

- **Comparison to Connect:**  KIP-405 keeps data in Kafka's log segment format in the remote tier, potentially making it directly queryable by Kafka-native tools. Kafka Connect transforms data into formats like Parquet or Avro, which are more suitable for general data lake analytics tools.

### **Custom Applications \(Kafka Clients \+ MinIO SDK)** 

For highly specific requirements or when the overhead of Kafka Connect is undesirable, you can write custom applications:

- **Producer/Consumer Logic:**  A Kafka consumer application can read messages from Kafka topics.

- **MinIO SDK:**  Within the consumer, use the MinIO SDK \(available for Java, Python, Go, etc.) to write the message data to MinIO buckets \[11\].

- **Pros:**  Maximum flexibility in data transformation, error handling, and target object naming.

- **Cons:**  Requires more development effort, and you become responsible for reliability, scalability, exactly-once processing \(if needed), and operational management, which Kafka Connect largely handles.


## **Best Practices for Kafka-MinIO Integration** 

### **Connector Configuration & Tuning** 

- **Tune**  ``` flush.size ``` **,**  ``` rotate.interval.ms ``` **, and**  ``` partition.duration.ms ``` **\(for TimeBasedPartitioner) carefully.**  Small values can lead to many small files in MinIO, impacting query performance and MinIO's own efficiency \[12\]. Large values might increase latency for data availability in MinIO and memory usage in Connect tasks.

- **Set**  ``` tasks.max ``` **appropriately**  for parallel processing, usually matching the number of partitions for the topics being sunk or a multiple thereof.

- **Configure Dead Letter Queues \(DLQs):**  Use settings like  ``` errors.tolerance ``` ,  ``` errors.log.enable ``` , and  ``` errors.deadletterqueue.topic.name ```  to handle problematic messages \(e.g., deserialization errors, schema mismatches) without stopping the connector \[6\].

### **MinIO Configuration and Data Organization** 

- **Address the Small File Problem:**  Besides connector tuning, MinIO itself has optimizations for small objects \(e.g., inline data for objects under a certain threshold, typically around 128KB) \[13\]. However, it's generally better to configure the sink connector to produce reasonably sized objects \(e.g., 64MB-256MB) for optimal S3 performance.

- **Use Hive-style Partitioning:**  If querying data with engines like Spark or Presto, ensure the S3 sink connector writes data in Hive-compatible partition structures \(e.g.,  ``` s3://mybucket/mytopic/year=2024/month=05/day=26/... ``` ).

### **Security** 

- **Secure Kafka and Kafka Connect:**  Implement authentication \(e.g., SASL) and authorization \(ACLs) for Kafka. Secure Kafka Connect REST API and worker configurations.

- **TLS for MinIO Communication:**  Ensure MinIO is configured with TLS. The Kafka Connect workers' JVM must trust MinIO's TLS certificate, especially if it's self-signed or from a private CA. This usually involves importing the certificate into the JVM's default truststore \( ``` cacerts ``` ) or a custom truststore specified via JVM system properties \(e.g.,  ``` Djavax.net.ssl.trustStore ``` ) \[14\]. Disabling certificate validation is not recommended for production.

- **MinIO Access Control:**  Create dedicated MinIO users/groups and policies for the S3 sink connector, granting only necessary permissions \(e.g.,  ``` s3:PutObject ``` ,  ``` s3:GetObject ``` ,  ``` s3:ListBucket ```  on the target bucket and prefixes) \[15\].

### **Monitoring** 

- **Kafka Connect Metrics:**  Monitor Kafka Connect worker and task MBeans via JMX. Key generic sink task metrics include  ``` sink-record-read-rate ``` ,  ``` put-batch-time-max-ms ``` ,  ``` offset-commit-success-percentage ``` , and error rates \[16\]. Specific S3 sink connectors might expose additional MBeans.

- **MinIO Metrics:**  Monitor MinIO using its Prometheus endpoint for metrics like  ``` minio_http_requests_duration_seconds_bucket ```  \(for PUT operations), error rates, disk usage, and network traffic \[17\].

- **Log Aggregation:**  Centralize logs from Kafka Connect workers for easier troubleshooting.

### **Data Lifecycle Management in MinIO** 

- Utilize MinIO's object lifecycle management policies to automatically transition older data to different storage classes \(if applicable within MinIO's setup) or expire/delete data that is no longer needed \[18\]. Rules can be prefix-based, aligning with the partitioning scheme used by the S3 sink \(e.g., expire objects under  ``` topics/my-topic/year=2023/ ```  after a certain period).


## **Common Challenges and Solutions** 

- **Small Files in MinIO:**

    - **Challenge:**  Leads to poor query performance and inefficient storage.

    - **Solution:**  Tune S3 sink connector's  ``` flush.size ```  and  ``` rotate.interval.ms ``` . Consider periodic compaction jobs on MinIO using tools like Apache Spark.

- **Configuration Errors:**

    - **Challenge:**  Incorrect MinIO endpoint, credentials, path-style access settings, or S3 region \(even if a placeholder for MinIO, some SDKs might require it) can cause connection failures \[19\].

    - **Solution:**  Double-check all connection parameters. Ensure the Kafka Connect worker can resolve and reach the MinIO endpoint.

- **Schema Evolution Issues:**

    - **Challenge:**  Changes in Kafka message schemas \(especially with Avro/Parquet) can break the S3 sink if not handled gracefully \(e.g.,  ``` SchemaProjectorException ``` ).

    - **Solution:**  Use a Schema Registry, define appropriate schema compatibility rules \(e.g.,  ``` BACKWARD ```  for sinks), and test schema changes thoroughly. Ensure converters and connector configurations for schema handling are correct.

- **Converter Installation/Classpath Issues:**

    - **Challenge:**   ``` ClassNotFoundException ```  for converters \(e.g., an Avro converter needed for Parquet output) if not correctly installed in Kafka Connect's plugin path.

    - **Solution:**  Ensure all necessary converter JARs and their dependencies are correctly deployed to each Kafka Connect worker and that the  ``` plugin.path ```  is configured correctly.

- **Performance Bottlenecks:**

    - **Challenge:**  Kafka Connect tasks not keeping up with Kafka topic production rates.

    - **Solution:**  Scale out Kafka Connect workers, increase  ``` tasks.max ```  for the connector, optimize connector configurations \(batch sizes, compression), and ensure sufficient network bandwidth between Connect and MinIO. Monitor MinIO performance for any server-side bottlenecks.

- **Idempotency and EOS Complications:**

    - **Challenge:**  Ensuring exactly-once delivery to S3-compatible storage is complex. Misconfiguration can lead to data loss or duplication.

    - **Solution:**  Use S3 sink connectors that explicitly support EOS. Carefully configure partitioners and rotation policies to maintain determinism. Understand the connector's specific mechanisms for achieving atomicity and handling retries.


## **Conclusion** 

Integrating Apache Kafka with MinIO provides a powerful and flexible solution for managing the lifecycle of real-time data. By leveraging Kafka Connect and S3 sink connectors, organizations can seamlessly offload event streams to MinIO for long-term storage, archival, and advanced analytics. While challenges exist, particularly around performance tuning, schema management, and achieving exactly-once semantics, careful planning, proper configuration, and adherence to best practices can lead to a robust and scalable data infrastructure. This combination empowers businesses to unlock the full value of their data, from real-time insights to historical analysis.


If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)






## **References** 

1. [Apache Kafka Documentation](https://kafka.apache.org/documentation/)

2. [Oracle GoldenGate Big Data Kafka Connect Handler Guide](https://docs.oracle.com/en/middleware/goldengate/big-data/21.11/gg-kafka-connect-handler/index.html)

3. [MinIO Documentation](https://min.io/docs/minio/linux/index.html)

4. [MinIO Architecture Guide](https://min.io/docs/minio/linux/operations/concepts/architecture.html)

5. [Building a Data Lake Using MinIO and Spark](https://blog.min.io/building-a-data-lake-using-minio-and-spark/)

6. [Cloudera S3 Sink Connector Configuration Guide](https://docs.cloudera.com/cem/1.4.0/kafka-connect-s3-sink-configuration/kafka-connect-s3-sink-configuration.pdf)

7. [Apicurio Registry with Confluent SerDes Guide](https://www.apicur.io/registry/docs/apicurio-registry/2.5.x/getting-started/confluent-serdes.html)

8. [Kafka Connect Cloud Storage Issues](https://github.com/confluentinc/kafka-connect-storage-cloud/issues/728)

9. [Confluent S3 Sink Connector EOS Guide](https://www.declarativesystems.com/2023/08/18/confluent-s3-sink-connector-eos.html)

10. [KIP-405: Kafka Tiered Storage](https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Kafka+Tiered+Storage)

11. [Getting Started with MinIO](https://www.baeldung.com/minio)

12. [Handling Small Files in Kafka Connect S3](https://forum.confluent.io/t/kafka-connect-s3-small-files-problem/11488)

13. [MinIO Small Object Optimization](https://blog.min.io/minio-optimizes-small-objects/)

14. [Configuring Spark S3A Client with Self-Signed MinIO](https://stackoverflow.com/questions/50125019/how-to-configure-spark-s3a-client-to-work-with-self-signed-minio)

15. [MinIO Policy-Based Access Control](https://min.io/docs/minio/linux/administration/identity-access-management/policy-based-access-control.html)

16. [Kafka Connect JMX Metrics Guide](https://docs.axual.io/axual/2023.2/self-hosted/monitoring/kafka-connect-jmx-metrics.html)

17. [Monitoring MinIO with Prometheus](https://min.io/docs/minio/linux/operations/monitoring/collect-minio-metrics-using-prometheus.html)

18. [MinIO Object Lifecycle Management](https://min.io/docs/minio/linux/administration/object-management/object-lifecycle-management.html)

19. [MinIO Issue: S3 Configuration](https://github.com/minio/minio/issues/3978)

20. [Apache Kafka Architecture - Getting Started with Apache Kafka](https://medium.com/analytics-vidhya/apache-kafka-architecture-getting-started-with-apache-kafka-771d69ac6cef)

21. [Deployment Architecture](https://min.io/docs/minio/linux/operations/concepts/architecture.html)


