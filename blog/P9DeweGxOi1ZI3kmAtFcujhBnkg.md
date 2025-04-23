---
title: "Biweekly #7: Index Caching and Grafana Dashboards Replica"
slug: "automq-biweekly-report-7"
date: "2024-02-09"
categories: ['Community']
image: "https://image.automq.com/20240809bot/roi5uo.png"
bg: "https://image.automq.com/20240809bot/roi5uo.png"
description: "Experience seamless data streaming with AutoMQ's cloud-native scalability, Kafka compatibility, and enhanced cost efficiency. Discover index caching optimization & advanced Grafana dashboards."
keywords: ["AutoMQ Kafka","cloud-native Kafka service","Kafka API compatibility","transaction index caching","timestamp index file caching","accelerated WAL recovery","Grafana dashboards","cluster performance monitoring","Broker dashboards","S3Stream internal operations","binary search optimization"]
---
# Biweekly \#7: Index Caching and Grafana Dashboards Replica


<div class="automq-EN">


import Admonition from '@theme/Admonition';



## Community Contributors List

This week's new community contributor: @lifepuzzlefun

https://github.com/AutoMQ/automq-for-rocketmq/pull/903

This PR optimizes the additional List copy during the binary search in LogCache

## AutoMQ mainline dynamics

### Transaction index and timestamp index file caching

https://github.com/AutoMQ/automq-for-kafka/pull/740

https://github.com/AutoMQ/automq-for-kafka/pull/743

https://github.com/AutoMQ/automq-for-kafka/pull/745

Designed file caching that is more suitable for small data, repeated reading, and binary search with skip reading, based on the querying characteristics of transaction and timestamp indices:

- Cache space limited to 200MB, does not scale linearly with the number of partitions;

- While persisting indices, data is simultaneously written to cache, allowing the cache space to support the merging of small Objects into large Objects in S3Stream, thus maintaining high efficiency in index query performance for AutoMQ Kafka;

## Accelerated WAL recovery

https://github.com/AutoMQ/automq-for-rocketmq/pull/910

By implementing a buffer reading mechanism, the recovery time of WAL has been accelerated from 92.7s to 15.3s

## Grafana User & Developer Dashboards

https://github.com/AutoMQ/automq-for-kafka/pull/778

New dashboards have been added for Grafana users and developers:

- In the user view, users can overview the entire cluster's performance and drill down to individual Broker dashboards, Topic dashboards, and Group dashboards as needed;

import doc1 from './P9DeweGxOi1ZI3kmAtFcujhBnkg/1.png';

<img src={doc1} width="70%"  />


- In the developer view, developers can monitor details such as Broker CPU, JVM, request throughput & latency, and the internal operations of S3Stream;

import doc2 from './P9DeweGxOi1ZI3kmAtFcujhBnkg/2.png';

<img src={doc2} width="70%"  />


## More Things





</div>