---
title: "Biweekly #4: Rapid Recovery from Unclean Shutdown and Trace Support"
slug: "automq-biweekly-report-4"
date: "2023-12-29"
categories: ['Community']
image: "https://image.automq.com/20240809bot/sa6txg.png"
bg: "https://image.automq.com/20240809bot/sa6txg.png"
description: "AutoMQ Biweekly #4: Experience rapid recovery from unclean shutdowns, enhance trace support, and benefit from cloud-native scalability and Kafka compatibility for efficient data handling."
keywords: ["AutoMQ Kafka","cloud-native Kafka service","Kafka API compatibility","Prometheus and Grafana","partition shutdown optimization","unclean shutdown recovery","core read/write trace support","large-scale partition clusters","storage layer metrics","Kraft metadata optimization"]
---
# Biweekly \#4: Rapid Recovery from Unclean Shutdown and Trace Support


<div class="automq-EN">


import Admonition from '@theme/Admonition';



## Community contributors list



## Main updates for AutoMQ for Kafka

### Comprehensive Metrics & Trace integration

[\#613](https://github.com/AutoMQ/automq/pull/613) Added a one-click script for launching Prometheus and Grafana, and automatically importing the AutoMQ Kafka dashboard

[\#845](https://github.com/AutoMQ/automq/pull/845) [\#848](https://github.com/AutoMQ/automq/pull/848) Enriched Metrics for the storage layer

import doc1 from './MYgNw62i3iYbO8kGY2jcl23knMc/1.png';

<img src={doc1} width="70%"  />


[\#866](https://github.com/AutoMQ/automq/pull/866) [\#610](https://github.com/AutoMQ/automq/pull/610) Core read/write link Trace support

import doc2 from './MYgNw62i3iYbO8kGY2jcl23knMc/2.png';

<img src={doc2} width="70%"  />


### Accelerated shutdown for large-scale single-machine partitions

[\#591](https://github.com/AutoMQ/automq/pull/591) Parallel partition shutdown optimization: from original node shutdown timeout optimized to a 45s completion of shutdown.

[\#858](https://github.com/AutoMQ/automq/pull/858) Stream shutdown acceleration: Refine the waiting for tasks uploading to S3 during shutdown, reducing the overall shutdown duration from 45s to 17s.

Through two optimizations, a total of 5000 partitions can now be shut down in just 17 seconds.

### Accelerated recovery from abnormal shutdowns

[\#596](https://github.com/AutoMQ/automq/pull/596) 800MiB partition unclean shutdown recovery time improved from 19s to 1.5s

In the original Apache Kafka®, after an unclean shutdown, the partition recovery process involves clearing the indexes of all segments where segment.endOffset \> recoverPoint, followed by extensive data reading from disk for index rebuilding. This leads to a prolonged recovery time due to the large volume of data involved.

AutoMQ Kafka optimizes the exception recovery process by starting recovery from the recoverPoint and enhancing it with more frequent checkpoints, limiting the data volume needed for single partition recovery after an unclean shutdown to within 50MiB, thereby achieving a predictable recovery time of 1.5 seconds.

### Support for a cluster with 100,000 Partitions & 200TB of storage, PART1

[\#857](https://github.com/AutoMQ/automq/pull/857) [\#612](https://github.com/AutoMQ/automq/pull/612) Optimizing memory usage for Kraft metadata in large-scale partition clusters, resulting in an 80% reduction in metadata memory footprint, with an expected memory usage of 120MiB for a cluster with 100,000 Partitions & 200TB.

## AutoMQ for RocketMQ® mainline dynamic

1. Enhancing the observability of the Remoting protocol: supplementing the production and consumption Metrics and Trace [\#844](https://github.com/AutoMQ/automq-for-rocketmq/pull/844)

2. Refactoring the Store layer's queue state machine [\#849](https://github.com/AutoMQ/automq-for-rocketmq/pull/849)







</div>