





![](https://image.automq.com/wiki/blog/stateless-vs-stateful-architecture-a-comprehensive-comparison/1.png)

![](https://image.automq.com/wiki/blog/stateless-vs-stateful-architecture-a-comprehensive-comparison/2.png)

![](https://image.automq.com/wiki/blog/stateless-vs-stateful-architecture-a-comprehensive-comparison/3.png)



## Overview

The choice between stateful and stateless architecture fundamentally shapes how applications handle data, scale, and respond to failures. This comprehensive blog explores the key differences, implementation approaches, and best practices for each architectural pattern.

## What is State?

State refers to a set of variables that can completely and uniquely represent the condition of a system at any given time\[4\]. In computing, state encompasses information such as:

- User authentication details

- Session information

- User preferences and settings

- Transaction history

- Application context

## Stateful Architecture: Concepts and Mechanisms

Stateful architecture maintains information about the client's session on the server side. The server "remembers" past interactions with clients and uses this information to inform future responses\[2\].

### How Stateful Architecture Works

In a stateful system, the server retains client session information and expects subsequent requests from the same client to be processed by the same server\[1\]. This creates a continuous conversational context between client and server.





**Practical Analogy:**  A stateful architecture resembles a restaurant with waiters who take detailed notes on customer preferences, order history, and table numbers. Only the same waiter can efficiently serve a specific customer because they possess the customer's state information\[1\].

### Real-World Examples

1. **Traditional Web Applications:**  Applications requiring login sessions where servers maintain user state

2. **Online Banking Systems:**  Track user authentication and transaction context

3. **Email Platforms:**  Maintain user login state across browsing sessions\[15\]

4. **Database Management Systems:**  Store transaction state and data relationships

### Implementations

- **Session Management:**  Server-side sessions using technologies like Redis, Memcached

- **Stream Processing:**  Stateful operations in Apache Kafka Streams \(aggregations, reductions)\[5\]

- **Container Orchestration:**  StatefulSets in Kubernetes for applications requiring persistent identity

## Stateless Architecture: Concepts and Mechanisms

In stateless architecture, each request from client to server must contain all information needed to understand and process that request\[2\]. The server doesn't rely on information from previous interactions.





### How Stateless Architecture Works

Each request in a stateless system is treated as an independent transaction, carrying all necessary data with it. No user session information is stored on the server between requests\[3\]. Instead, state data is typically stored in centralized databases or caches accessible by all servers\[1\].

**Practical Analogy:**  A stateless restaurant operates with "forgetful" waiters who don't recognize returning customers or recall preferences. They record all orders in a central computer system that any waiter can access, allowing any server to help any customer efficiently\[1\].

### Real-World Examples

1. **RESTful APIs:**  Each HTTP request contains all needed information\[2\]

2. **Content Delivery Networks \(CDNs):**  Deliver content based solely on the current request

3. **Modern Streaming Services:**  Allow seamless continuation across multiple devices\[20\]

4. **Microservices Architectures:**  Independent services communicate through stateless interfaces

### Implementations

- **Authentication:**  JWT \(JSON Web Tokens) for stateless authorization

- **API Design:**  RESTful and GraphQL APIs

- **Caching Solutions:**  Redis, Hazelcast for external state management

- **Stream Processing:**  Stateless operations in Apache Flink or AutoMQ Data Transforms\[11\]\[12\]

## Side-by-Side Comparison


| **Characteristic**<br/> | **Stateful Architecture**<br/> | **Stateless Architecture**<br/> |
| - | - | - |
| **State Management**<br/> | Maintains session data on servers<br/> | Stores state externally \(database/cache)<br/> |
| **Request Processing**<br/> | Requires sticky sessions to route requests to same server<br/> | Any server can process any request<br/> |
| **Fault Tolerance**<br/> | Lower - server failure may lose session data<br/> | Higher - no critical session data lost if server fails<br/> |
| **Scalability**<br/> | Limited - adding servers requires session sharing mechanisms<br/> | High - servers can be added/removed easily<br/> |
| **Resource Utilization**<br/> | Higher server memory requirements to store state<br/> | More efficient server resource usage<br/> |
| **Complexity**<br/> | Simpler individual request handling<br/> | More complex request preparation \(must include all context)<br/> |
| **Data Redundancy**<br/> | Lower - state stored once on server<br/> | Higher - state information sent with each request<br/> |
| **Load Balancing**<br/> | Requires sticky sessions configuration<br/> | Supports any load balancing strategy<br/> |
| **Authentication**<br/> | Server-maintained sessions<br/> | Token-based \(JWT) or cookie-based approaches<br/> |
| **Development Complexity**<br/> | Can be simpler for developers initially<br/> | Requires more careful API design<br/> |

## Best Practices

### Stateful Architecture

1. **Implement Session Replication:**  Ensure session data is replicated across servers to prevent data loss

2. **Use Distributed Caching:**  Employ technologies like Redis or Hazelcast for shared state

3. **Plan for Failover:**  Design systems to handle server failures without losing critical state

4. **Optimize State Size:**  Minimize the amount of state data stored to reduce memory footprint

5. **State Partitioning:**  Divide state data based on usage patterns to improve performance

### Stateless Architecture

1. **Externalize Application State:**  Store session data in stateful backing services like databases\[8\]

2. **Design for Horizontal Scaling:**  Build applications that can easily add/remove instances to match demand\[8\]

3. **Adopt Immutable Infrastructure:**  Replace components instead of updating them for consistency\[8\]

4. **Use Token-Based Authentication:**  Implement JWT or similar stateless authentication mechanisms

5. **Implement Proper Caching Strategies:**  Optimize performance while maintaining statelessness

## Use Cases: When to Choose Each Architecture

In practice, many modern applications blend these approaches, using stateless interfaces for scalability and resilience while managing necessary state in distributed databases or caching layers. The decision to use stateful or stateless architecture should be guided by the specific requirements of the application, including the complexity of user interactions, the need for personalization, expected traffic patterns, and the desired level of operational simplicity.

### Ideal for Stateful Architecture

Stateful architecture is particularly well-suited for applications that require a persistent conversational context between the client and the server. For example, online banking platforms and e-commerce sites often need to maintain detailed user sessions, including authentication status, shopping cart contents, and transaction histories. In these scenarios, the application must remember the user's identity and activities across multiple interactions, making stateful design essential.

Real-time collaborative tools, such as document editors or chat applications, also benefit from stateful approaches, as they need to synchronize changes and user presence across sessions. Additionally, some legacy enterprise systems and applications with complex workflows may find stateful design more straightforward, as the overhead of passing complete state information with every request could become prohibitive or negatively impact performance.

### Ideal for Stateless Architecture

On the other hand, stateless architecture excels in environments where scalability, reliability, and simplicity are paramount. Modern web services, especially those designed for cloud-native or microservices deployments, often favor statelessness because it allows any server instance to handle any request, facilitating effortless horizontal scaling and load balancing. Stateless design is also ideal for high-traffic APIs, content delivery networks, and serverless computing platforms, where rapid provisioning and fault tolerance are critical.

By externalizing state to centralized data stores or caches, these systems can recover quickly from failures and scale dynamically to meet fluctuating demand. Stateless architecture is also advantageous for services that need to be highly available and distributed across multiple geographic regions, as it minimizes dependencies on any single server or data center.

## Decision Framework

When choosing between stateful and stateless architectures, consider these factors:

1. **Scalability Requirements:**  If horizontal scaling is critical, prefer stateless

2. **Complexity of State:**  More complex state management may benefit from stateful design

3. **Fault Tolerance Needs:**  Higher reliability requirements favor stateless approaches

4. **Development Resources:**  Assess team capability to handle complexity of each approach

5. **User Experience Requirements:**  Consider if personalization needs stateful context

## Conclusion

The choice between stateful and stateless architecture represents a fundamental design decision with far-reaching implications for application scalability, reliability, and complexity. While stateful architectures offer advantages in maintaining user context and providing personalized experiences, stateless architectures excel in scalability, fault tolerance, and alignment with modern cloud-native paradigms.

Most modern systems implement a hybrid approach-stateless service interfaces with externalized state management-to gain the benefits of both patterns. As distributed systems continue to evolve, understanding these architectural foundations remains essential for creating robust, scalable, and maintainable applications.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)





## References:

1. [Stateful vs Stateless Architectures Explained - freeCodeCamp](https://www.freecodecamp.org/news/stateful-vs-stateless-architectures-explained/)

2. [What is Stateful vs Stateless Architecture - Design Gurus](https://www.designgurus.io/answers/detail/what-is-stateful-vs-stateless-architecture)

3. [Stateful vs Stateless Architecture: Differences, Pros & Cons - LinkedIn](https://www.linkedin.com/pulse/stateful-vs-stateless-architecture-differences-pros-cons-rashid-l5uzc)

4. [Stateful vs Stateless Architecture - Splunk Blog](https://www.splunk.com/en_us/blog/learn/stateful-vs-stateless.html)

5. [Stateful Operations in Kafka Streams - Confluent Developer](https://developer.confluent.io/courses/kafka-streams/stateful-operations/)

6. [Stateful Stream Processing with Apache Flink - Confluent Developer](https://developer.confluent.io/courses/apache-flink/stateful-stream-processing/)

7. [Stateful and Stateless Consumer on Kafka - Stack Overflow](https://stackoverflow.com/questions/64025398/stateful-and-stateless-consumer-on-kafka)

8. [12 Best Practices for Stateless Cloud Native Apps - ZeePalm](https://www.zeepalm.com/blog/12-best-practices-for-stateless-cloud-native-apps)

9. [Testing Your Apache Kafka Data with Confidence - Conduktor](https://conduktor.io/blog/testing-your-apache-kafka-data-with-confidence-2023)

10. [Conduktor Gateway Documentation](https://docs.conduktor.io/gateway/)

11. [Comparing Flink vs Redpanda Data Transforms - Redpanda Blog](https://www.redpanda.com/blog/comparing-flink-vs-redpanda-data-transforms)

12. [Redacting JSON with Data Transforms - Redpanda Blog](https://www.redpanda.com/blog/redacting-json-with-data-transforms)

13. [Stateful and Stateless Applications Guide - XenonStack](https://www.xenonstack.com/insights/stateful-and-stateless-applications)

14. [Client Applications Architecture - Confluent Cloud](https://docs.confluent.io/cloud/current/client-apps/architecture.html)

15. [Understanding Stateful vs Stateless Architectures - Redis](https://redis.io/glossary/stateful-vs-stateless-architectures/)

16. [Running Apache Kafka on Kubernetes - Confluent](https://www.confluent.io/en-gb/online-talks/stateful-stateless-and-serverless-running-apache-kafka-on-kubernetes/)

17. [ksqlDB Architecture and Advanced Features - Confluent](https://www.confluent.io/blog/ksqldb-architecture-and-advanced-features/)

18. [Stateful vs Stateless Architecture Guide - NinjaOne](https://www.ninjaone.com/blog/stateful-vs-stateless-architecture/)

19. [Understanding Stateful vs Stateless Architecture - Spiceworks](https://www.spiceworks.com/tech/cloud/articles/stateful-vs-stateless/)

20. [Stateful vs Stateless Applications Explained - YouTube](https://www.youtube.com/watch?v=QDiPjMWeVC0)

21. [Stateful vs Stateless Architecture Overview - RenovaCloud](https://renovacloud.com/en/stateful-vs-stateless-architecture-overview/)

22. [Understanding Stateless Architecture - System Design Codex](https://newsletter.systemdesigncodex.com/p/stateless-architecture)

23. [Choosing the Right Backend Architecture - F22 Labs](https://www.f22labs.com/blogs/stateful-vs-stateless-choosing-the-right-backend-architecture/)

24. [Stateful vs Stateless Firewall - Fortinet](https://www.fortinet.com/resources/cyberglossary/stateful-vs-stateless-firewall)

25. [Stateful vs Stateless Applications - Red Hat](https://www.redhat.com/en/topics/cloud-native-apps/stateful-vs-stateless)

26. [Difference Between Stateful and Stateless API - GrafferSid](https://graffersid.com/difference-between-stateful-and-stateless-api/)

27. [Why Stateless Architecture Won - Virtasant](https://www.virtasant.com/blog/stateful-vs-stateless-architecture-why-stateless-won)

28. [Stream Processing Guide - Confluent](https://www.confluent.io/learn/stream-processing/)

29. [Stream Processing Video Guide - Confluent](https://videos.confluent.io/watch/nVYgRt8RwmVyJi8Qi78vsq)

30. [Understanding Stream Processing - YouTube](https://www.youtube.com/watch?v=wztNQy1ESwU)

31. [Stream Processing: Stateless vs Stateful](https://www.decodable.co/blog/stream-processing-stateless-vs-stateful)

32. [Stateful Stream Processing - Apache Flink Documentation](https://nightlies.apache.org/flink/flink-docs-release-1.14/docs/concepts/stateful-stream-processing/)

33. [Kafka Streams Concepts and Architecture](https://docs.confluent.io/platform/current/streams/concepts.html)

34. [Serverless Event Stream Processing Guide](https://www.confluent.io/blog/serverless-event-stream-processing/)

35. [Putting the Micro into Microservices - Confluent](https://www.confluent.io/online-talk/putting-the-micro-into-microservices/)

36. [Event Streaming with Kafka - Video Guide](https://videos.confluent.io/watch/yoZcuazDjDDTcj1sRnaD3J)

37. [How Kafka Streams Works - Guide to Stream Processing](https://www.confluent.io/blog/how-kafka-streams-works-guide-to-stream-processing/)

38. [Taking Stateful Stream Processing to the Next Level with Kafka and Flink](https://www.confluent.io/ja-jp/kafka-summit-london18/taking-stateful-stream-processing-to-the-next-level-with-kafka-and-flink/)

39. [Confluent's Twitter Update on Stream Processing](https://twitter.com/confluentinc/status/1469005626282024964)

40. [Conductor \(Software) - Wikipedia](https://en.wikipedia.org/wiki/Conductor_(software))

41. [Comparing Flink vs Redpanda Data Transforms](https://www.redpanda.com/blog/comparing-flink-vs-redpanda-data-transforms)

42. [Stateful vs Stateless Architecture Guide - NinjaOne](https://www.ninjaone.com/blog/stateful-vs-stateless-architecture/)

43. [Best Practices to Secure Stateless REST Applications](https://dzone.com/articles/best-practices-to-secure-stateless-rest-applicatio)

44. [Netflix Conductor: A Microservices Orchestrator](http://techblog.netflix.com/2016/12/netflix-conductor-microservices.html)

45. [Understanding Stateful vs Stateless Architecture - Video Guide](https://www.youtube.com/watch?v=vVuEEdrSTwI)

46. [Choosing the Right Fit: Stateful vs Stateless Architectures](https://www.linkedin.com/pulse/stateful-vs-stateless-architectures-choosing-right-fit-osama-ahmed-vp4tf)

47. [Stateless Architecture: The Key to Scalability](https://blog.bytebytego.com/p/stateless-architecture-the-key-to)

48. [Conduktor Platform Installation Guide](https://docs.conduktor.io/platform/get-started/installation/hardware/)

49. [Stream Processing with Apache Flink ETL](https://www.redpanda.com/blog/stream-processing-apache-flink-etl)

50. [Guide to Stateful and Stateless Applications - XenonStack](https://www.xenonstack.com/insights/stateful-and-stateless-applications)

51. [The Importance of Stateless Architecture in Authorization Systems](https://www.cerbos.dev/blog/the-importance-of-stateless-architecture-in-authorization-systems)

52. [Proactive Safeguarding with Conduktor Gateway](https://conduktor.io/blog/proactive-safeguarding-with-conduktor-gateway)

53. [Faust Stream Processing Guide](https://www.redpanda.com/blog/faust-stream-processing)

54. [Redpanda vs Kafka Comparison](https://www.redpanda.com/compare/redpanda-vs-kafka)

55. [Stateful vs Stateless Architectures Explained](https://www.freecodecamp.org/news/stateful-vs-stateless-architectures-explained/)

56. [SNI Routing in Conduktor Gateway](https://docs.conduktor.io/gateway/how-to/sni-routing/)

57. [Data Streaming and AI in Financial Services Industry \(Part 2)](https://www.redpanda.com/blog/data-streaming-ai-financial-services-industry-part-2)

58. [Event Stream Processing and Event Streaming Platform Guide](https://www.redpanda.com/guides/event-stream-processing-event-streaming-platform)

59. [Kafka Use Cases in Stream Processing](https://www.redpanda.com/guides/kafka-use-cases-stream-processing)

60. [Getting Started with Redpanda Connect](https://docs.redpanda.com/redpanda-connect/get-started/about/)

61. [Event Stream Processing: Flink vs Spark](https://www.redpanda.com/guides/event-stream-processing-flink-vs-spark)

62. [How to Scale Stateful Services Effectively](https://dev.to/adityabhuyan/how-to-scale-stateful-services-effectively-10fl)

63. [Stateless Microservices Example: Delayed Delivery Queues](https://solace.com/blog/stateless-microservices-example-delayed-delivery-queues/)

64. [Understanding Stateful vs Stateless Architectures](https://redis.io/glossary/stateful-vs-stateless-architectures/)

65. [How to Monitor Your Serverless Application](https://www.readysetcloud.io/blog/allen.helton/how-to-monitor-your-serverless-application/)

66. [Running Stateful Applications in Kubernetes](https://www.infoq.com/articles/kubernetes-stateful-applications/)

67. [Designing Stateless Idempotent Microservices](https://www.linkedin.com/advice/1/how-can-you-design-stateless-idempotent-microservices)

68. [Basics of Stateful vs Stateless Architecture](https://bizety.com/2022/12/16/basics-of-stateful-vs-stateless-architecture/)

69. [Stateful vs Stateless Architecture: Differences, Pros and Cons](https://www.linkedin.com/pulse/stateful-vs-stateless-architecture-differences-pros-cons-rashid-l5uzc)

70. [Architecture Design Pattern for Horizontally Scalable Microservices](https://www.reddit.com/r/microservices/comments/v0h4p6/architecture_design_pattern_for_horizontally/)

71. [10 Microservice Best Practices for Building Scalable and Resilient Apps](https://dev.to/somadevtoo/10-microservice-best-practices-for-building-scalable-and-resilient-apps-1p0j)

72. [Building a Microservices Ecosystem with Kafka Streams and KSQL](https://www.confluent.io/blog/building-a-microservices-ecosystem-with-kafka-streams-and-ksql/)

73. [Inside ksqlDB: Stateless Operations](https://developer.confluent.io/courses/inside-ksqldb/stateless-operations/)

74. [Stateful Serverless Architectures with ksqlDB & AWS Lambda](https://www.confluent.io/ja-jp/resources/white-paper/stateful-serverless-architectures-with-ksqldb-aws-lambda/)

75. [Stateful, Stateless and Serverless: Running Apache Kafka on Kubernetes](https://www.confluent.io/fr-fr/online-talks/stateful-stateless-and-serverless-running-apache-kafka-on-kubernetes/)

76. [Stateful Serverless Architectures with ksqlDB & AWS Lambda](https://www.confluent.io/resources/white-paper/stateful-serverless-architectures-with-ksqldb-aws-lambda/)

77. [Event Sourcing: Event-Driven vs State-Based](https://developer.confluent.io/courses/event-sourcing/event-driven-vs-state-based/)

78. [Stateless vs Stateful Stream Processing with Kafka Streams and Apache Flink](https://www.kai-waehner.de/blog/2024/12/27/stateless-vs-stateful-stream-processing-with-kafka-streams-and-apache-flink/)

79. [Understanding State Management in Stream Processing](https://www.youtube.com/watch?v=LYf05ArIkzA)

80. [Apache Flink: Overkill for Simple Stateless Stream Processing?](https://www.kai-waehner.de/blog/2025/01/14/apache-flink-overkill-for-simple-stateless-stream-processing/)

81. [Stateful and Stateless Processing in Kafka Streams](https://www.codefro.com/2023/10/03/stateful-and-stateless-processing-in-kafka-streams/)

82. [Testing Your Apache Kafka Data with Confidence](https://conduktor.io/blog/testing-your-apache-kafka-data-with-confidence-2023)

83. [Managing Services with IBM Conductor](https://www.ibm.com/docs/SSZU2E_2.5.0/managing_services/services_conductor.html)

84. [Introduction to OpenStack HA State Management](https://docs.openstack.org/ocata/ha-guide-draft/intro-os-ha-state.html)

85. [IBM Services ASC Management Guide](https://www.ibm.com/docs/pl/SSZU2E_2.4.1/manage_services/services_asc.html)

86. [What is Stateful Stream Processing?](https://www.linkedin.com/posts/wylde_what-is-stateful-stream-processing-activity-7204165397137297411-qMUS)

87. [Kafka GitOps for Efficient Scaling](https://conduktor.io/blog/kafka-gitops-for-efficient-scaling)

88. [Conduktor Gateway Environment Variables Configuration](https://docs.conduktor.io/gateway/configuration/env-variables/)

89. [12 Best Practices for Stateless Cloud-Native Apps](https://www.zeepalm.com/blog/12-best-practices-for-stateless-cloud-native-apps)

90. [Best Approaches & Practices to Create Stateful Microservices](https://stackoverflow.com/questions/51623293/what-are-the-best-approaches-practices-to-create-stateful-microservices)

91. [Different Approaches to Building Stateful Microservices in the Cloud-Native World](https://www.javaadvent.com/2021/12/different-approaches-to-building-stateful-microservices-in-the-cloud-native-world.html)

92. [Microservices Best Practices to Remember](https://www.techtarget.com/searchapparchitecture/tip/Microservices-best-practices-to-remember)

93. [Microservices State Management: Handling Stateful Services in a Stateless System](https://moldstud.com/articles/p-microservices-state-management-handling-stateful-services-in-a-stateless-system)

94. [Stateless Microservices Accelerate Change](https://www.digital-alpha.com/stateless-microservices-accelerate-change/)

95. [Stateful, Stateless and Serverless: Running Apache Kafka on Kubernetes](https://www.confluent.io/online-talks/stateful-stateless-and-serverless-running-apache-kafka-on-kubernetes/)

96. [Modernize Your Application Architecture with Microservices](https://www.confluent.io/es-es/online-talks/modernize-your-application-architecture-microservices/)

97. [Kafka Streams: Stateful Operations](https://developer.confluent.io/courses/kafka-streams/stateful-operations/)

98. [Stateful Microservices with Apache Kafka and Spring Cloud Stream](https://www.confluent.io/events/kafka-summit-london-2022/stateful-microservices-with-apache-kafka-and-spring-cloud-stream/)

99. [How Real-Time Stream Processing Safely Scales with ksqlDB](https://www.confluent.io/blog/how-real-time-stream-processing-safely-scales-with-ksqldb/)

100. [What We Learned Building Confluent Cloud](https://www.confluent.io/blog/what-we-learned-building-confluent-cloud/)


