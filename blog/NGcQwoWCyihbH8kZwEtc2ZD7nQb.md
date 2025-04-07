---
title: "Biweekly #10: Launch of Version 1.0.5 and Enhanced AutoBalancing Scheduling"
slug: "automq-biweekly-report-10"
date: "2024-05-19"
categories: ['Community']
image: "https://image.automq.com/20240809bot/d2r11s.png"
bg: "https://image.automq.com/20240809bot/d2r11s.png"
description: "AutoMQ Version 1.0.5 enhances performance with size-based log rolling, scalable object deletion, and AutoBalancing scheduling for optimized cloud-native Kafka compatibility."
keywords: ["AutoMQ 1.0.5 release","enhanced AutoBalancing scheduling","Kafka API compatibility","log rolling changes","large-scale object deletion","ABA partitioning issue","batching interval strategy","community contributors","cloud-native Kafka service","data infrastructure"]
---
# Biweekly \#10: Launch of Version 1.0.5 and Enhanced AutoBalancing Scheduling


<div class="automq-EN">


import Admonition from '@theme/Admonition';



## Community contributors list

## AutoMQ master dynamics

### AutoMQ version 1.0.5 released

https://github.com/AutoMQ/automq/releases/tag/1.0.5

- The default log rolling method has been changed from hourly to size-based, maintaining log space usage below 5GiB;

- Enhanced performance for large-scale object deletion, enabling the simultaneous deletion of more than 100,000 objects;

- Addressing consumption issues that arise from rapid reassignment in extreme ABA partitioning scenarios;

### Accelerating scheduling via AutoBalancing;

https://github.com/AutoMQ/automq/pull/1181

- Implement actions generated from optimization using a batching interval strategy;

- Batching constraints: Actions targeting a single node should not exceed 50 within a single batch;

- Interval: There is a 5-second gap between each batch;







</div>