







The use cases for AutoMQ are categorized according to the deployment model as follows:

- **Self-hosted Open Source Version:** You can independently deploy and maintain the open-source version of AutoMQ in a private cloud environment.

- **Purchase Commercial Version:** By utilizing the commercial version and services provided by the AutoMQ team, you can receive technical support and maintenance services from the AutoMQ team. The commercial version is available in two forms:

    - **AutoMQ Cloud** 
    The fully managed cloud service version provided by the AutoMQ team, which is particularly suitable for public cloud environments.

    - **AutoMQ Enterprise** 
    The commercial version software provided by the AutoMQ team for private clouds, known as **AutoMQ Enterprise.**

## Open Source Version

AutoMQ's open source version operates under the [Apache License 2.0](https://github.com/AutoMQ/automq/blob/main/LICENSE), with all related feature source code accessible in the [GitHub repository](https://github.com/AutoMQ/automq). Despite being production-ready and extensively adopted by industry leaders, managing distributed storage software independently can present significant challenges. For best practices in deployment, operation, monitoring, and performance optimization, please reach out to [community support](https://www.automq.com/contact).

## Commercial Version

The commercial version of AutoMQ is tailored for enterprise-level needs, offering fully managed operations along with an SLA commitment. It provides significant optimizations and enhancements in crucial areas such as fault recovery, disaster recovery, elasticity, and observability compared to the open source version. A detailed comparison is as follows:

<table>
    <thead>
        <tr>
            <th colspan="1" rowspan="1">
                -
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                AutoMQ Open Source Version
                <br/>
            </th>
            <th colspan="3" rowspan="1">
                AutoMQ Commercial Edition
                <br/>
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Product Name</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <strong>AutoMQ</strong>
                <br/>
            </td>
            <td colspan="2" rowspan="1">
                <strong>AutoMQ Cloud</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <strong> AutoMQ Enterprise</strong>
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Service Form</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Free Software
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                SaaS Fully Managed Service [1]
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                BYOC Fully Managed Service [2]
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Commercial Software [3]
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Deployment Environment</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Public Cloud or Private Cloud:
                <br/>
                <ul>
                    
<li>AWS</li>

                    
<li>Alibaba Cloud</li>

                    
<li>Tencent Cloud</li>

                    
<li>Huawei Cloud</li>

                    
<li>Baidu Cloud</li>

                    
<li>CTyun</li>

                    
<li>MinIO</li>

                    
<li>Ceph</li>

                    
<li>CubeFS</li>

                </ul>
            </td>
            <td colspan="2" rowspan="1">
                Mainstream public cloud providers supported:
                <br/>
                <ul>
                    
<li>AWS</li>

                    
<li>Azure</li>

                    
<li>GCP</li>

                    
<li>Alibaba Cloud</li>

                    
<li>Tencent Cloud</li>

                    
<li>Huawei Cloud</li>

                    
<li>Baidu Cloud</li>

                    
<li>China Telecom Cloud</li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                For private cloud, the following storage technology stack is supported:
                <br/>
                <ul>
                    
<li>MinIO</li>

                    
<li>Ceph</li>

                    
<li>CubeFS</li>

                    
<li>HDFS</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Resource Ownership</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                IaaS resources owned by the user
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                IaaS resources owned by AutoMQ's cloud account
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                IaaS resources owned by the user's cloud account
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                IaaS Resource Ownership by Users
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Data Sovereignty</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                100% Private, data remains within the user's private network
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                100% Secure, managed by the trusted AutoMQ company cloud account management
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                100% Private, data remains within the user's VPC
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                100% private; data remains within the user's private network
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Operations Method</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Self-deployment and operation
                <br/>
            </td>
            <td colspan="2" rowspan="1">
                One-click activation via cloud marketplace, official website, etc., offering fully managed services covering the following scenarios:
                <br/>
                <ul>
                    
<li>Deployment</li>

                    
<li>Version upgrades (new features and bug fixes)</li>

                    
<li>Parameter tuning</li>

                    
<li>System alerts[4]</li>

                    
<li>Online issue troubleshooting[5]</li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                All operational tasks are carried out by the customer, with remote technical support provided by the AutoMQ team.
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                **Payment Methods**
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                [Optional] Subscribe to Technical Consultation
                <br/>
            </td>
            <td colspan="2" rowspan="1">
                <ul>
                    
<li>Pay-as-you-go: Pay per usage on an hourly basis</li>

                    
<li>Monthly/Annual Package: Prepay for specified configurations and benefits</li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Annual Subscription: Pay annually for specified configurations and benefits</li>

                    
<li>Perpetual License: A one-time purchase for software usage rights</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Cost Structure</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Machine Resource Costs (self-provided)</li>

                    
<li>Operations and Development Manpower Investment</li>

                    
<li>
                        <strong>Commercial Paid Technical Consultation (Optional)</strong>
                    </li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                Software service fee (pricing includes cloud resources)
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Software service fee (pricing excludes cloud resources)</li>

                    
<li>Cloud resource fees (paid to cloud providers)</li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Software service fee (pricing excludes machine resources)</li>

                    
<li>Machine resource fees (self-provided)</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Technical Support</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>None</li>

                    
<li>Community Technical Support</li>

                </ul>
            </td>
            <td colspan="2" rowspan="1">
                <ul>
                    
<li>Professional Technical Support</li>

                    
<li>Online Emergency Response Support</li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Expert Technical Support</li>

                    
<li>Online Emergency Response Support</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Applicable Scenarios</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Initial PoC Testing</li>

                    
<li>Recommended for production applications only if the client has a substantial in-house development team</li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                Public Cloud Customer Default Options
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Some public cloud customers prefer to utilize IaaS discounts, maintain data within the VPC, and agree to operational authorization.
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                This is relevant for customers in finance, government, and enterprises that require data sovereignty and complete environmental isolation.
                <br/>
            </td>
        </tr>
    </tbody>
</table>


- \[1\] involves deploying both the control and data planes of AutoMQ Cloud into a separate VPC under AutoMQ company's main account, which connects to the customer's VPC through VPC PrivateLink or VPC Peering.

- \[2\] involves deploying both the control and data planes of AutoMQ Cloud into the customer's main account VPC.

- \[3\] refers to deploying both the control and data planes of AutoMQ Enterprise into the customer's private cloud. The customer is responsible for operations and maintenance, while AutoMQ provides technical support and version upgrades.

- \[4\] During the operation of the AutoMQ Server, logs, metrics, and diagnostic data generated will be stored in a separate object storage Bucket. Customers need to grant cross-account access to this Bucket to AutoMQ's main account. The AutoMQ SaaS platform will analyze the customer's cluster logs and metrics in real-time to ensure stable operation through monitoring by AutoMQ's professional R&D team.

- \[5\] AutoMQ Server is equipped with automatic fault recovery capabilities, monitoring various cluster performance metrics in real time, and isolating any nodes that exhibit anomalies. This facilitates fault recovery before the application is impacted, a process that typically completes within minutes. Subsequently, engineers from the AutoMQ team will perform backend fault cause analysis.



> If you need to evaluate or learn more about the commercial edition, [please fill out the form and our product experts will contact you shortly.](https://www.automq.com/contact)


## Product Capability Comparison List

<table>
    <thead>
        <tr>
            <th colspan="1" rowspan="1">
                **Capability Group**
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                **Capability Item**
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                **Open Source Version**
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                **Commercial Version**
                <br/>
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan="1" rowspan="3">
                Cloud-Native Architecture Design
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Second-level partition reassignment
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Minute-level smooth scaling
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                100% compatible with Apache Kafka
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="4">
                Continuous data rebalancing
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Traffic throughput-based scheduling
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Load balancing based on request call pressure
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Automatic identification of cold data reads
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Automatic identification of slow nodes
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="6">
                Disaster recovery
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Automatic self-healing for server downtime
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Node Hang Self-Healing
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
                Supports proactive scheduling, isolation, and recovery capabilities for the following fault scenarios:
                <br/>
                <ul>
                    
<li>Network jitter isolation and recovery</li>

                    
<li>Server hang isolation and recovery</li>

                    
<li>FullGC isolation and recovery</li>

                    
<li>Slow Request Isolation Recovery</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Multi-AZ Disaster Recovery
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Implement Inter-Zone recovery based on Regional EBS
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Object Storage Disaster Recovery
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Support cross-region write disaster recovery for S3, with automatic failover
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Block Storage Disaster Recovery
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Supports quick persistence of hot data to backup EBS
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Multi-Cloud Disaster Recovery
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Supports cross-cluster route disaster recovery, including message offset and consumption state reassignment
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="7">
                Elasticity & Cost Optimization
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Storage Elasticity
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Kernel natively supports on-demand usage of S3
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Kernel natively supports on-demand usage of S3
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Traffic supports elastic scaling
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Support for multiple EBS and multiple WALs
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Support for Single Cluster Multi-Bucket Read/Write
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Multi-Metric Linked Elasticity
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Supports multi-metric linked elasticity, including CPU, memory, and network throughput, offering
                <strong>enhanced adaptability to complex stress scenarios</strong>
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Scheduled Elastic Scaling
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅Out-of-the-box functionality
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Large-scale Spot Instances
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
                Spot termination risks need to be addressed
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅Out-of-the-box, customize Spot instance ratio and scale based on business requirements
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="2">
                Visual management
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Cluster Reassignment Tools
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Provides seamless, managed reassignment tools
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Web Console
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Comes with a ready-to-use console
                <br/>
                <ul>
                    
<li>One-click cluster scaling and configuration adjustments</li>

                    
<li>Version management, including upgrades and rollbacks</li>

                    
<li>CRUDL management for topics, groups, and clusters</li>

                    
<li>Status queries for backlog, traffic hotspots distribution, etc.</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="6">
                Observability
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                JMX Metrics
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Prometheus
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Provides custom metrics store dump functionality
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Integration with OTLP
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Grafana Dashboard
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Provides ready-to-use visualization dashboards
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Monitoring Alerts
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅ Offers ready-to-use monitoring alert templates to simplify configuration
                <br/>
                <ul>
                    
<li>Operational anomaly alerts</li>

                    
<li>Stack alerts, etc.</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Audit Logs
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅Comes with built-in event auditing capabilities (using operational S3 buckets)
                <br/>
                <ul>
                    
<li>Operational action events</li>

                    
<li>Automatic rebalancing events</li>

                    
<li>Exception Events</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="3">
                Integration
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Kafka Connect
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                MirrorMaker2
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                SSO/LDAP/AD Integration
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="4">
                DevOps Automation
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Kafka Admin API/CLI
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Kubernetes
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Terraform
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Cluster Management REST APIs
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="9">
                Supported Cloud Providers
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                AWS
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Azure
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Google Cloud Platform
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Alibaba Cloud
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Tencent Cloud
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Huawei Cloud
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Baidu Cloud
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Tianyi Cloud
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Mobile Cloud
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="4">
                Supported Storage Technology Stack
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                MinIO
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Ceph
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                CubeFS
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                HDFS
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="3">
                Software Artifacts
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Binary
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Docker
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Cloud Machine Image
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ✅
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="2">
                Expert Services
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Support Channels
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Community Support
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Enterprise Ticketing Service
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                Expert Dedicated Support
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                ❌
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Product Integration Consultation</li>

                    
<li>Business Architecture Consulting</li>

                    
<li>Cluster Risk System Review</li>

                    
<li>Key Business Window Safeguarding</li>

                </ul>
            </td>
        </tr>
    </tbody>
</table>


## Related Content

[Software Artifact▸](https://www.automq.com/docs/automq/releases/software-artifact)




