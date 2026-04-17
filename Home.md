# AutoMQ - A Diskless Kafka® on S3

AutoMQ is a cloud-native, stateless fork of Apache Kafka® that offloads storage to S3 (or any S3-compatible storage like MinIO). It delivers **10x cost savings** and **scaling in seconds** while maintaining **100% Kafka compatibility**.

<p>
  📖&nbsp <a href="https://www.automq.com/docs/automq/what-is-automq/overview?utm_source=github_wiki" target="_blank"><b>Documentation</b></a>&nbsp&nbsp&nbsp
  🔥&nbsp <a href="https://account.automq.cloud?utm_source=github&utm_medium=wiki&utm_campaign=playground" target="_blank"><b>Explore AutoMQ Playground</b></a>&nbsp&nbsp&nbsp
  💬&nbsp <a href="https://go.automq.com/slack" target="_blank"><b>Slack Community</b></a>&nbsp&nbsp&nbsp
  📧&nbsp <a href="https://www.automq.com/contact?utm_source=github_wiki" target="_blank"><b>Contact Us</b></a>
</p>

> **📢 This Wiki provides a brief overview only.** For comprehensive documentation, tutorials, and the latest updates, please visit our **[Documentation Site](https://www.automq.com/docs/automq/what-is-automq/overview?utm_source=github_wiki)**. Have questions? Join our **[Slack Community](https://go.automq.com/slack)** to connect with the team and other users.

## Why AutoMQ

- **10x Cost Effective** — Object storage as primary storage, no multi-replica overhead, zero cross-AZ traffic. [See cost comparison →](https://www.automq.com/docs/automq/benchmarks/cost-effective-automq-vs-apache-kafka?utm_source=github_wiki)
- **Scaling in Seconds** — Stateless brokers scale in/out within seconds, with built-in auto-scaling and auto-balancing.
- **High Reliability** — Leverage object storage to achieve zero RPO, RTO in seconds and 99.999999999% durability.
- **Cold Reads Don't Block Writes** — Storage-compute separation eliminates I/O contention.
- **100% Kafka Compatible** — Drop-in replacement via minimal storage layer swap, not a protocol reimplementation.

## Quick Start

```shell
curl -O https://raw.githubusercontent.com/AutoMQ/automq/refs/tags/1.5.5/docker/docker-compose.yaml && docker compose -f docker-compose.yaml up -d
```

> **Prerequisites**: Docker 20.x+, Docker Compose v2, 4 GB+ RAM for Docker, ports 9092 and 9000 available.

For production deployment, please refer to our **[Deployment Guide](https://www.automq.com/docs/automq/deployment/deploy-multi-nodes-cluster-on-linux?utm_source=github_wiki)**.

## Learn More

| Resource | Link |
|----------|------|
| Architecture | [Overview](https://www.automq.com/docs/automq/architecture/overview?utm_source=github_wiki) |
| Benchmarks | [AutoMQ vs. Apache Kafka](https://www.automq.com/docs/automq/benchmarks/automq-vs-apache-kafka-benchmarks-and-cost?utm_source=github_wiki) |
| Deploy on Kubernetes | [Guide](https://www.automq.com/docs/automq/deployment/deploy-multi-nodes-cluster-on-kubernetes?utm_source=github_wiki) |
| Observability & Metrics | [Full Metrics List](https://www.automq.com/docs/automq/observability/metrics?utm_source=github_wiki) |
| Enterprise Edition | [Contact Us](https://www.automq.com/contact?utm_source=github_wiki) |
| AWS Marketplace | [Free Trial](https://docs.automq.com/automq-cloud/getting-started/install-byoc-environment/aws/install-env-from-marketplace?utm_source=github_wiki) |

## Contributing

- Report bugs via [GitHub Issues](https://github.com/AutoMQ/automq/issues)
- Check out [good first issues](https://github.com/AutoMQ/automq/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) to get started
- See [Contributing Guide](https://github.com/AutoMQ/automq/blob/main/CONTRIBUTING_GUIDE.md) for details

## License

AutoMQ is released under the [Apache 2.0 License](https://github.com/AutoMQ/automq/blob/main/LICENSE).

---
Apache®, Apache Kafka®, Kafka®, Apache Iceberg®, Iceberg® and associated open source project names are trademarks of the Apache Software Foundation.
