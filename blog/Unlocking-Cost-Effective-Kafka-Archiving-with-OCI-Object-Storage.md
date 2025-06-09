





![](https://image.automq.com/wiki/blog/cost-effective-kafka-archiving-oci-object-storage-integration/1.png)

![](https://image.automq.com/wiki/blog/cost-effective-kafka-archiving-oci-object-storage-integration/2.png)



## **Overview** 

Integrating Kafka with OCI Object Storage addresses several key needs in data pipeline architectures:

- **Cost Optimization** : Kafka brokers traditionally store data on local disks, which can be expensive for long-term retention or large data volumes. OCI Object Storage provides a much more cost-effective alternative for storing older, less frequently accessed data \[1, 2\].

- **Long-Term Data Retention & Archival** : Many regulatory and business requirements mandate long-term data retention. Object storage is ideal for this, offering durability and accessibility for historical data analysis or compliance.

- **Decoupling Compute and Storage** : Separating Kafka's processing \(brokers) from its long-term storage allows for independent scaling. You can scale your broker resources based on throughput needs and your object storage based on retention needs.

- **Data Lake Integration** : Data stored in OCI Object Storage can be easily accessed by other big data processing and analytics services within OCI, such as OCI Data Flow \(based on Apache Spark) or queried using services like Oracle Database with  ``` DBMS_CLOUD ```  \[3\].

- **Improved Disaster Recovery** : Storing critical Kafka data in a highly durable and replicated object storage service like OCI Object Storage can simplify disaster recovery strategies.


## **Core Concepts: Kafka and OCI Object Storage** 

### **Apache Kafka Fundamentals** 

Kafka is a distributed streaming platform that allows you to publish and subscribe to streams of records, similar to a message queue or enterprise messaging system. Key Kafka concepts include:

- **Topics** : Categories or feed names to which records are published.

- **Partitions** : Topics are split into partitions, which are ordered, immutable sequences of records. Partitions allow for parallelism.

- **Brokers** : Kafka servers that store data and serve client requests.

- **Producers** : Client applications that publish \(write) streams of records to Kafka topics.

- **Consumers** : Client applications that subscribe to \(read and process) streams of records from Kafka topics.

- **Log Segments** : Data within a partition is stored in log segments, which are individual files on the broker's disk.





### **OCI Object Storage Fundamentals** 

OCI Object Storage is a high-performance, scalable, and durable storage platform. Key features include:

- **Buckets** : Logical containers for storing objects. Buckets exist within a compartment in an OCI tenancy.

- **Objects** : Any type of data \(e.g., log files, images, videos) stored as an object. Each object consists of the data itself and metadata about the object.

- **Namespace** : Each OCI tenancy has a unique, uneditable Object Storage namespace that spans all compartments and regions. Bucket names must be unique within a namespace.

- **Durability & Availability** : OCI Object Storage is designed for high durability and availability, automatically replicating data across fault domains or availability domains depending on the storage tier and region.

- **S3 Compatibility API** : OCI Object Storage provides an Amazon S3-compatible API, allowing many existing S3-integrated tools and SDKs to work with OCI Object Storage with minimal changes \[4, 5\]. This is a crucial feature for Kafka integration.

- **Storage Tiers** : Offers different storage tiers \(e.g., Standard, Infrequent Access, Archive) to optimize costs based on data access patterns.

### **Mechanisms for Kafka Integration with OCI Object Storage** 

There are two primary mechanisms for integrating Kafka with OCI Object Storage: **Kafka Connect S3 Sink**  and **Tiered Storage** .


## **Kafka Connect with an S3-Compatible Sink** 

Kafka Connect is a framework for reliably streaming data between Apache Kafka and other systems. You can use a "sink" connector to export data from Kafka topics to an external store. Since OCI Object Storage offers an S3-compatible API, S3 sink connectors can be used to move Kafka data into OCI Object Storage buckets.

### **How it Works:** 

1. The S3 sink connector subscribes to specified Kafka topics.

2. It reads data from these topics.

3. It batches the data and writes it as objects to a designated OCI Object Storage bucket.

4. The connector handles data formatting \(e.g., Avro, Parquet, JSON), partitioning of data within the bucket \(often by Kafka topic, partition, and date), and ensures exactly-once or at-least-once delivery semantics to object storage.

### **OCI Configuration for Kafka Connect S3 Sink:** 

- **OCI Customer Secret Keys** : Generate S3 Compatibility API keys \(Access Key ID and Secret Access Key) for an OCI IAM user \[6\]. These keys will be used by the S3 sink connector to authenticate with OCI Object Storage.

- **Environment Variables** : Set  ``` AWS_ACCESS_KEY_ID ```  and  ``` AWS_SECRET_ACCESS_KEY ```  environment variables on the Kafka Connect worker nodes using the generated OCI keys \[7\].

- **Connector Properties** :

    - ``` s3.region ``` : Your OCI region \(e.g.,  ``` us-ashburn-1 ``` ).

    - ``` store.url ```  or  ``` s3.endpoint ``` : The OCI S3 compatibility endpoint:  ``` https://<namespace>.compat.objectstorage.<region>.oraclecloud.com ```  \[7\].

    - ``` s3.pathstyle.access ```  \(or similar property like  ``` s3.path.style.access.enabled ``` ): Should be set to  ``` true ``` , as OCI Object Storage typically requires path-style access for its S3-compatible API \[8\]. Many modern S3 connectors default to path-style access.

    - ``` format.class ``` : Specifies the data format for objects stored in OCI \(e.g.,  ``` io.confluent.connect.s3.format.avro.AvroFormat ``` ).

    - ``` storage.class ``` :  ``` io.confluent.connect.s3.storage.S3Storage ``` .

    - Other properties control batching, flushing, partitioning, error handling, etc.

### **Example S3 Sink Connector Configuration for OCI Object Storage** 

```

// Example S3 Sink Connector Configuration for OCI Object Storage
{
  "name": "s3-sink-oci-example",
  "config": {
    "connector.class": "io.confluent.connect.s3.S3SinkConnector", // Or other S3 sink connector
    "tasks.max": "1",
    "topics": "my_topic_to_archive",
    "s3.bucket.name": "my-oci-kafka-archive-bucket",
    "s3.region": "us-ashburn-1", // Your OCI region
    "store.url": "https://<your_namespace>.compat.objectstorage.us-ashburn-1.oraclecloud.com", // OCI S3 endpoint
    "flush.size": "10000",
    "format.class": "io.confluent.connect.s3.format.json.JsonFormat",
    "storage.class": "io.confluent.connect.s3.storage.S3Storage",
    "partitioner.class": "io.confluent.connect.storage.partitioner.TimeBasedPartitioner",
    "path.format": "'year'=YYYY/'month'=MM/'day'=dd/'hour'=HH",
    "partition.duration.ms": "3600000", // Hourly partitions
    "locale": "en-US",
    "timezone": "UTC",
    "s3.path.style.access.enabled": "true" // Explicitly set, though often default
  }
}

```

## **Tiered Storage** 

Tiered storage is a feature in some Kafka distributions and also an emerging capability in open-source Apache Kafka \(via KIP-405) that allows Kafka brokers themselves to offload older log segments from local broker storage to a remote, cheaper storage system like OCI Object Storage \[9\].

### **How it Works \(General Concept):** 

1. **Local Tier** : Kafka brokers continue to write new data to their local disks \(the "hot" tier) for low-latency reads and writes.

2. **Remote Tier** : As data segments age and become less frequently accessed, the broker asynchronously copies these segments to the remote storage tier \(e.g., OCI Object Storage).

3. **Metadata Management** : The broker maintains metadata about which segments are local and which are remote.

4. **Data Access** :

    - Consumers requesting recent data are served from the local tier.

    - Consumers requesting older data \(that has been tiered) will have that data transparently fetched from the remote tier \(OCI Object Storage) by the broker. This might incur higher latency compared to local reads.

5. **Retention** : Local retention policies can be set for a shorter duration, while data in the remote tier can be retained for much longer, aligning with cost and compliance needs.

### **OCI Configuration for Tiered Storage:** 

The specific configuration depends on the Kafka distribution or the KIP-405 plugin being used. However, the principles for S3-compatible storage are similar:

- **S3 Endpoint Override** : Configure the Kafka broker or plugin with the OCI S3 compatibility endpoint:  ``` https://<namespace>.compat.objectstorage.<region>.oraclecloud.com ``` .

- **OCI Region** : Specify your OCI region.

- **Authentication** : Provide OCI Customer Secret Keys \(Access Key ID and Secret Key) through configuration files, environment variables, or IAM instance principals if brokers run on OCI Compute.

- **Path-Style Access** : Ensure path-style access is enabled.

- **Bucket Information** : Specify the OCI bucket to be used for tiered data.

### **Example properties for a KIP-405 RemoteStorageManager plugin for OCI** 

```

# Example properties for a KIP-405 RemoteStorageManager plugin for OCI
# Actual property names may vary based on the specific plugin implementation.
rsm.config.storage.backend.class=com.example.S3RemoteStorageManager
rsm.config.s3.endpoint=https://<your_namespace>.compat.objectstorage.<oci_region>.oraclecloud.com
rsm.config.s3.region=<oci_region>
rsm.config.s3.bucket.name=my-kafka-tiered-storage-bucket
rsm.config.s3.access.key.id=<OCI_customer_access_key>
rsm.config.s3.secret.access.key=<OCI_customer_secret_key>
rsm.config.s3.path.style.access.enabled=true

```

Some Kafka distributions provide this capability as a built-in feature, and their documentation will specify the exact properties for S3-compatible tiered storage configuration targeting OCI.


## **Comparison of Approaches** 


| **Feature**<br/> | **Kafka Connect S3 Sink**<br/> | **Tiered Storage \(Broker-Integrated)**<br/> |
| - | - | - |
| **Mechanism**<br/> | Separate Kafka Connect cluster/workers<br/> | Integrated into Kafka brokers<br/> |
| **Data Offload**<br/> | Data copied from topics to Object Storage<br/> | Log segments moved from local to remote store<br/> |
| **Consumer Access**<br/> | Consumers read from Kafka; data in OCI is for archival/analytics<br/> | Consumers can read older data transparently via brokers \(may incur latency)<br/> |
| **Complexity**<br/> | Requires managing Kafka Connect<br/> | Managed within the Kafka cluster<br/> |
| **Broker Impact**<br/> | Minimal impact on broker storage \(data consumed by Connect)<br/> | Reduces broker disk usage for older data<br/> |
| **Latency \(for old data)**<br/> | N/A \(data is offline from Kafka perspective)<br/> | Higher for reads from remote tier<br/> |
| **Use Case**<br/> | Archival, data lake ingestion, batch analytics<br/> | Infinite retention within Kafka abstraction, cost saving on broker storage<br/> |
| **Compacted Topics**<br/> | Supported for archival<br/> | Support varies by implementation \(KIP-405 typically doesn't, some distributions do)<br/> |
| **OCI S3 Endpoint**<br/> | Configured in Connect worker/connector<br/> | Configured in broker settings/plugin<br/> |
| **OCI Auth**<br/> | OCI IAM user keys for Connect workers<br/> | OCI IAM user keys or instance principals for brokers<br/> |


## **Best Practices for Kafka with OCI Object Storage** 

### **IAM Policies** 

- Follow the principle of least privilege. Create dedicated OCI IAM users or dynamic groups \(for OCI Compute instances) for Kafka brokers \(if using tiered storage) or Kafka Connect workers.

- Grant these principals only the necessary permissions \(e.g.,  ``` manage object-family ```  or more granular  ``` object-put ``` ,  ``` object-get ``` ,  ``` object-delete ``` ,  ``` list-buckets ``` ) on the specific OCI bucket\(s) they need to access \[10\].

- Example Policy for a dynamic group:

```

Allow dynamic-group <kafka_component_dynamic_group_name> to manage object-family in compartment <your_compartment_name> where target.bucket.name = '<your_kafka_bucket_name>'
Allow dynamic-group <kafka_component_dynamic_group_name> to use buckets in compartment <your_compartment_name> where target.bucket.name = '<your_kafka_bucket_name>'

```

### **OCI Bucket Configuration** 

- Use separate buckets for different Kafka clusters or purposes.

- Enable server-side encryption \(SSE) for data at rest. OCI Object Storage encrypts all data by default \[11\]. Consider using Customer-Managed Keys \(CMK) via OCI Vault for enhanced control.

- Enable versioning on buckets if you need to protect against accidental overwrites or deletions, though this increases storage costs.

- Implement Object Lifecycle Management policies to transition data to cheaper storage tiers \(e.g., Infrequent Access, Archive) or delete it after a certain period, based on your retention requirements \[12\].

### **Data Formats** 

- For Kafka Connect S3 sink, choose a format suitable for your downstream use cases.

    - **Apache Avro** : Good for schema evolution and compact binary storage; often used with a schema registry.

    - **Apache Parquet** : Columnar format, excellent for analytical queries on data lakes. Data is often converted from Avro \(streaming format) to Parquet \(analytics format) in object storage.

### **Security** 

- Use HTTPS for all connections to OCI Object Storage. The OCI S3-compatible endpoint uses HTTPS.

- Securely manage OCI Customer Secret Keys. Use OCI Vault for storing secrets, or environment variables in secure environments. For Kafka Connect, some frameworks allow for  ``` ConfigProvider ```  plugins to fetch secrets from secure stores \[13\].

- Use OCI Network Security Groups \(NSGs) or Security Lists to restrict network access to Kafka brokers and Connect workers.

- If Kafka components run within an OCI VCN, use a Service Gateway to access OCI Object Storage without traffic traversing the public internet \[14\].

### **Performance & Cost** 

- Tune Kafka Connect S3 sink properties \(e.g.,  ``` flush.size ``` ,  ``` rotate.interval.ms ``` ) to balance between write frequency to OCI and data freshness/latency.

- For tiered storage, be mindful of the potential latency impact for consumers reading older, tiered data \[15\]. Segment size can also impact remote read performance.

- Monitor OCI Object Storage costs, paying attention to storage volume, request rates \(PUT, GET, LIST), and data retrieval costs \(especially from archive tiers).

- Use appropriate OCI Object Storage tiers. Standard tier for frequently accessed archival data, Infrequent Access for less frequent, and Archive for long-term cold storage.

### **Monitoring** 

- Monitor Kafka Connect worker JMX metrics \(e.g., task status, records sent, errors).

- For tiered storage, monitor broker metrics related to remote storage operations \(if exposed by the implementation), such as upload/download rates, errors, and latency.

- Monitor OCI Object Storage metrics via OCI Monitoring service:  ``` PutRequests ``` ,  ``` GetRequests ``` ,  ``` ListRequests ``` ,  ``` ClientErrors ```  \(4xx),  ``` ServerErrors ```  \(5xx),  ``` StoredBytes ``` ,  ``` FirstByteLatency ```  for the target bucket \[16\]. Correlate these with Kafka-side metrics.


## **Conclusion** 

Integrating Apache Kafka with OCI Object Storage offers a powerful solution for managing streaming data archives efficiently and cost-effectively. Whether using Kafka Connect S3 sinks for offloading data to a data lake or leveraging tiered storage for extending Kafka's own storage capacity, OCI provides a robust and scalable backend. By understanding the mechanisms, correctly configuring the integration, and following best practices for security and IAM, organizations can unlock significant benefits for their real-time data pipelines and long-term data retention strategies.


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

1. [OCI Object Storage FAQ](https://www.oracle.com/cloud/storage/object-storage/faq/)

2. [Kafka Connect S3 Sink Connector Documentation](https://docs.cloudera.com/cem/latest/kafka-connect-s3-sink-connector/index.html)

3. [Oracle Database Cloud Service DBMS_CLOUD Package](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_CLOUD.html#GUID-4282A707-849E-4ACC-9489-5919A3A7A690)

4. [Using the S3 Compatibility API with Object Storage](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/s3compatibleapi.htm)

5. [OCI Object Storage S3 Compatibility API Guide](https://www.ateam-oracle.com/post/oci-object-storage-s3-compatibility-api)

6. [Managing Customer Secret Keys in OCI](https://docs.oracle.com/en-us/iaas/Content/Identity/Tasks/managingcredentials.htm#Working_with_Customer_Secret_Keys)

7. [Oracle Object Storage and Confluent Connector Integration Guide](https://github.com/oracle-quickstart/oci-confluent-platform/blob/main/docs/Oracle_Object_Storage_and_Confluent_Connector.md)

8. [Amazon S3 Path-Style vs Virtual Hosted-Style Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html#path-style-access)

9. [KIP-405: Kafka Tiered Storage Design](https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Add+Tiered+Storage+support+to+Kafka)

10. [Configuring OCI Object Storage Access Control Policies](https://blogs.oracle.com/cloud-infrastructure/post/configuring-oci-object-storage-access-control-policies)

11. [OCI Object Storage Encryption Overview](https://docs.oracle.com/en-us/iaas/Content/Object/Concepts/objectstorageoverview.htm#Encryption)

12. [Using Object Lifecycle Management in OCI](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingobjectlifecyclepolicies.htm)

13. [Confluent Connect Secrets Management](https://docs.confluent.io/platform/current/connect/security/connect-secrets-management.html)

14. [OCI Storage Gateway Overview](https://docs.oracle.com/en-us/iaas/Content/StorageGateway/Concepts/storagegatewayoverview.htm)

15. [Understanding Kafka Tiered Storage Workloads](https://www.instaclustr.com/blog/sizing-kafka-tiered-storage-part-1-understanding-the-workload/)

16. [OCI Monitoring Metrics Overview](https://docs.oracle.com/en-us/iaas/Content/Monitoring/Concepts/monitoringoverview.htm#Metrics)

17. [Apache Kafka Architecture - Getting Started with Apache Kafka](https://medium.com/analytics-vidhya/apache-kafka-architecture-getting-started-with-apache-kafka-771d69ac6cef)


