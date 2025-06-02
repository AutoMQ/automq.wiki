







AutoMQ is a next-generation Apache Kafka distribution reimagined with cloud-native principles, fully compatible with Apache Kafka protocols and features. This document provides a comprehensive overview of AutoMQ's compatibility across different versions.

## Apache Kafka Compatibility Overview

AutoMQ strategically leverages the Apache Kafka computing layer code, making only minimal modifications in the storage layer. This approach ensures full compatibility with relevant versions of Apache Kafka. Applications built on Apache Kafka can transition to AutoMQ seamlessly.

During the compatibility verification phase, AutoMQ employed Apache Kafka's test case projects and successfully passed the tests for relevant versions. Below are the specific data:

<table>
    <thead>
        <tr>
            <th colspan="1" rowspan="1">
                **Apache Kafka Testing Modules**
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                **Passed Use Cases**
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                **Total Number of Use Cases**
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                **Failed Use Cases**
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                **Failure Reasons**
                <br/>
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan="1" rowspan="1">
                sanity_check
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                41
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                48
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                7
                <br/>
            </td>
            <td colspan="1" rowspan="7">
                The failed use cases are relevant only to Zookeeper mode, and since AutoMQ runs in KRaft mode, these specific use cases are not applicable.
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                client
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                37
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                86
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                49
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                tools
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                8
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                9
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                1
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                benchmark
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                58
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                120
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                62
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                core
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                95
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                348
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                253
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                connect &amp; streams
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                100
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                291
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                191
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Total
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                339
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                902
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                563
                <br/>
            </td>
        </tr>
    </tbody>
</table>




AutoMQ corresponds directly to Apache Kafka version numbers. For details on the compatibility between AutoMQ and Apache Kafka versions, please refer to the [Release Notes▸](https://github.com/AutoMQ/automq/releases/). Each AutoMQ version ensures compatibility with Kafka Client, Connector, Proxy, and other components within the Apache Kafka ecosystem.


AutoMQ achieves adaptation to Apache Kafka by replacing micro facets at the storage layer, allowing for swift adaptation to new community versions. It supports the latest updates to Apache Kafka versions within T+1 month.



## Compatibility with Products in the Apache Kafka Ecosystem

AutoMQ's complete compatibility with Apache Kafka enables seamless integration with all ecosystem products. The following Apache Kafka ecosystem products have passed AutoMQ's compatibility tests and are available for use.

### Data Analysis

- [RisingWave▸](https://www.automq.com/docs/automq/integrations/data-analysis/risingwave)

- [Databend▸](https://www.automq.com/docs/automq/integrations/data-analysis/databend)

- [Timeplus▸](https://www.automq.com/docs/automq/integrations/data-analysis/timeplus)

- [Apache Doris▸](https://www.automq.com/docs/automq/integrations/data-analysis/apache-doris)

- [Flink▸](https://www.automq.com/docs/automq/integrations/data-analysis/flink)

- [StarRocks▸](https://www.automq.com/docs/automq/integrations/data-analysis/starrocks)

### Object Storage

- [MinIO▸](https://www.automq.com/docs/automq/integrations/object-storage/minio)

- [Ceph▸](https://www.automq.com/docs/automq/integrations/object-storage/ceph)

- [CubeFS▸](https://www.automq.com/docs/automq/integrations/object-storage/cubefs)



### Kafka UI

- [Kafdrop▸](https://www.automq.com/docs/automq/integrations/kafka-ui/kafdrop)

- [Redpanda Console▸](https://www.automq.com/docs/automq/integrations/kafka-ui/redpanda-console)



### Observability

- [Prometheus/VictoriaMetrics▸](https://www.automq.com/docs/automq/integrations/observability/prometheus)

- [Guance Cloud▸](https://www.automq.com/docs/automq/integrations/observability/guance-cloud)

- [Flashcat▸](https://www.automq.com/docs/automq/integrations/observability/flashcat)

### Data Integration

- [CloudCanal▸](https://www.automq.com/docs/automq/integrations/data-integration/cloudcanal)

- [Debezium▸](https://www.automq.com/docs/automq/integrations/data-integration/debezium)

- [Airbyte▸](https://www.automq.com/docs/automq/integrations/data-integration/airbyte)


