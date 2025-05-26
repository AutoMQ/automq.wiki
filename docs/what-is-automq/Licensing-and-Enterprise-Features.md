







Users can follow the deployment methods listed below to install and use AutoMQ:

- **Install the Open Source Version:** Deploy and operate the AutoMQ open-source version within your private network environment or data center.

- **AutoMQ Cloud Service (Recommended):** Simplify the process by directly enabling the AutoMQ Cloud service in a public cloud environment, thereby avoiding installation and maintenance hassles. AutoMQ Cloud is a fully managed, maintenance-free cloud service provided by the AutoMQ team. For more details, please refer to the [reference documentation](https://www.automq.com/docs/automq-cloud/getting-started/install-byoc-environment/aws/install-env-from-marketplace).


AutoMQ Cloud provides developers with a two-week free trial credit worth $1,400, without the need for credit card registration or payment information.



## Open Source Version

The open-source version of AutoMQ is covered under the [Apache License 2.0](https://github.com/AutoMQ/automq/blob/main/LICENSE), and the source code for all related functionalities is available for review in the [GitHub project](https://github.com/AutoMQ/automq). The AutoMQ open-source edition is fully production-ready and widely deployed across numerous industry-leading enterprises; however, significant challenges remain with self-hosting distributed storage software. For best practices in the open-source community regarding deployment, operations, monitoring, and performance tuning, please reach out to [Community Support](https://www.automq.com/contact).



## Product Comparison

Below is a comparison between the AutoMQ Open Source edition and AutoMQ Cloud:

<table>
    <thead>
        <tr>
            <th colspan="1" rowspan="1">
                **Product Name**
                <br/>
            </th>
            <th colspan="1" rowspan="1">
                **AutoMQ Open-source Edition**
                <br/>
            </th>
            <th colspan="2" rowspan="1">
                <strong>AutoMQ Cloud</strong>
                <br/>
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan="1" rowspan="1">
                **Service Models**
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Free Software
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Fully Managed SaaS [1]
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Fully Managed BYOC [2]
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                **Deployment Environment**
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Supported cloud providers:
                <br/>
                <ul>
                    
<li>AWS</li>

                    
<li>Other cloud providers (compatible with the S3 API)</li>

                </ul>
                <br/>
                Private data center, requires the provision of the following storage software
                <br/>
                <ul>
                    
<li>MinIO</li>

                    
<li>Ceph</li>

                    
<li>CubeFS</li>

                </ul>
            </td>
            <td colspan="2" rowspan="1">
                Supported mainstream cloud providers:
                <br/>
                <ul>
                    
<li>AWS</li>

                    
<li>Azure</li>

                    
<li>GCP</li>

                    
<li>Alicloud</li>

                    
<li>Tencent Cloud</li>

                    
<li>Huawei Cloud</li>

                    
<li>Baidu Cloud</li>

                    
<li>Tianyuan Cloud</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                **Resource Ownership**
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                IaaS resources are owned by the user.
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                IaaS resources are owned by the AutoMQ company's cloud account.
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                IaaS resources are owned by the user's cloud account.
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                **Data Sovereignty**
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                100% Private: Data remains within the user's private network
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                100% Secure: Managed by a trusted AutoMQ company cloud account
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                100% Private: Data does not exit the user's VPC
                <br/>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Operations Method</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Self-deployment and operations
                <br/>
            </td>
            <td colspan="2" rowspan="1">
                Effortlessly access our services through channels like the cloud marketplace and our official website, offering fully managed services that address the following scenarios:
                <br/>
                <ul>
                    
<li>Deployment</li>

                    
<li>Version upgrades (new features and bug fixes)</li>

                    
<li>Parameter tuning</li>

                    
<li>System alerts</li>

                    
<li>Online Issue Resolution [4]</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Payment Methods</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <a href="https://automq66.feishu.cn/share/base/form/shrcnoqxslhYkujx6ULiMxOqkGh">[Optional] Subscribe to Technical Consulting</a>
                <br/>
            </td>
            <td colspan="2" rowspan="1">
                <ul>
                    
<li>Pay-as-you-go: Billed based on hourly usage</li>

                    
<li>Annual or Monthly Packages: Pay upfront for predetermined specifications and benefits</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                **Cost Structure**
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
- Machine resource costs (self-provided)

                    
- Operations and development manpower investment

                    
<li>
                        **Paid Commercial Technical Consultation (Optional)**
                    </li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                Software service fees (pricing includes cloud resources)
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Software service fee (pricing excludes cloud resources)</li>

                    
<li>Cloud resource costs (paid directly to cloud providers)</li>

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

                    
<li>Community-based technical support</li>

                </ul>
            </td>
            <td colspan="2" rowspan="1">
                <ul>
                    
<li>Expert technical support</li>

                    
<li>Online emergency response support</li>

                </ul>
            </td>
        </tr>
        <tr>
            <td colspan="1" rowspan="1">
                <strong>Applicable scenarios</strong>
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                <ul>
                    
<li>Initial PoC testing</li>

                    
<li>Production application is recommended only for customers with significant investment in their in-house R&D team</li>

                </ul>
            </td>
            <td colspan="1" rowspan="1">
                Default Options for Public Cloud Customers
                <br/>
            </td>
            <td colspan="1" rowspan="1">
                Some public cloud customers prefer to leverage IaaS discounts, maintain data within the VPC, and provide operational authorization.
                <br/>
            </td>
        </tr>
    </tbody>
</table>


- \[1\] involves deploying both the control plane and the data plane of AutoMQ Cloud within a dedicated VPC under AutoMQ company's primary account and connecting to the customer's VPC through VPC PrivateLink or VPC Peering.

- \[2\] involves deploying both the control plane and the data plane of AutoMQ Cloud under the customer's primary account VPC.

- \[3\] During AutoMQ Server operation, logs, metrics, and diagnostic data are stored in a separate object storage bucket. The customer must authorize AutoMQ team's primary account for cross-account access to this bucket. The AutoMQ SaaS platform analyzes the customer's cluster logs and metrics in real-time, with AutoMQ's expert R&D team ensuring stable operation of the customer's cluster in the background.

- \[4\] AutoMQ Server is outfitted with automatic fault recovery capabilities, offering real-time monitoring of various cluster performance metrics and automatically isolating any nodes that show anomalies. This ensures fault recovery occurs before any failure impacts the application, usually completing this process within minutes. Following this, engineers from the AutoMQ team carry out a backend analysis to determine the fault's causes.

> If you're interested in evaluating our cloud services or need paid technical support, [please fill out the form, and our product experts will get in touch with you promptly.](https://www.automq.com/contact)



