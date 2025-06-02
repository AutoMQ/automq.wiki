







AutoMQ is a cloud-native, redesigned distribution of Kafka that fully utilizes cloud object storage services. It can build the storage layer using object storage from major cloud providers or storage software.

### Object Storage URI Construction

The URI is a unique identifier used by AutoMQ to represent writes to object storage, adhering to established standards to reconcile differences among various object storage service providers. The URI components are as follows: `s3` specifies the protocol; `xxx_bucket` indicates the specific bucket; `region` and `endpoint` are additional parameters used by different vendors to locate the bucket.

Ultimately, replace the variables in the configuration templates `global.config` and `global.envs` from [Deploy Multi-Nodes Cluster on Linux▸](https://www.automq.com/docs/automq/deployment/deploy-multi-nodes-cluster-on-linux) to generate the final configuration files.


| Provider | Type | URI Example |
| - | - | - |
| AWS | Cloud Provider | s3://xxx_bucket?region=us-east-1 |
| AWS-CN | Cloud Provider | s3://xxx_bucket?region=cn-northwest-1&endpoint=https://s3.amazonaws.com.cn |
| ALIYUN | Cloud Provider | s3://xxx_bucket?region=oss-cn-shanghai&endpoint=https://oss-cn-shanghai.aliyuncs.com |
| OCI<br/> | Cloud Provider<br/> | s3://xxx_bucket?region=us-ashburn-1&endpoint=https://xxx_namespace.compat.objectstorage.us-ashburn-1.oraclecloud.com&pathStyle=true<br/> |
| CEPH<br/> | Storage Software<br/> | s3://xxx_bucket?region=us-west-2&endpoint=http://127.0.0.1:80<br/> |
| CubeFS<br/> | Storage Software<br/> | s3://xxx_bucket?region=us-west-2&endpoint=http://10.1.0.240:17410<br/> |
| MinIO<br/> | Storage Software<br/> | s3://xxx_bucket?region=us-west-2&pathStyle=true&endpoint=http://10.1.0.240:9000<br/> |


If the ```s3.wal.path``` is set, you can also include the ```batchInterval``` and ```maxBytesInBatch``` parameters in the URI to control the submit interval and the maximum size of bytes per batch, respectively. The default settings are ```batchInterval=250``` milliseconds and ```maxBytesInBatch=8388608``` bytes.



### Cloud Object Storage Configuration



It is recommended to refer to the [Policy](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-policy-language-overview.html) and [Endpoint & Region](https://docs.aws.amazon.com/general/latest/gr/s3.html) links in the AWS documentation to get detailed configuration instructions for IAM and S3.


In a production environment, it is advisable to scope IAM Policy permissions to specific buckets to avoid unintended authorizations.



```

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:AbortMultipartUpload",
                "s3:DeleteObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "*"
            ]
        }
    ]
}

```


We recommend reviewing the [Policy](https://www.alibabacloud.com/help/oss/user-guide/tutorial-use-ram-policies-to-control-access-to-oss) and [Endpoint & Region](https://help.aliyun.com/oss/user-guide/regions-and-endpoints) links to refer to Alibaba Cloud documentation for more detailed configuration instructions on RAM and OSS.


In a production environment, it is advisable to narrow the RAM Policy authorization scope down to specific buckets to avoid unintended authorizations.



```

{
    "Version": "1",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "oss:PutObject",
                "oss:AbortMultipartUpload",
                "oss:GetObject",
                "oss:DeleteObject"
            ],
            "Resource": [
                "acs:oss:*:*:automq-data",
                "acs:oss:*:*:automq-ops"
            ]
        }
    ]
}

```


Since the AWS S3 SDK cannot directly access GCP Cloud Storage, the open-source version of AutoMQ cannot run directly on Google Cloud Storage. If you need to run AutoMQ on GCP, it is recommended to [contact the AutoMQ team](https://www.automq.com/contact) for enterprise support, as the enterprise version of AutoMQ is compatible with GCP Cloud Storage.


[Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs) is not compatible with the AWS S3 network protocol; therefore, the open-source version of AutoMQ cannot run directly on Azure Blob Storage. Users can address this as follows:

- Set up your own S3 Proxy to access Blob Storage.

- [Contact the AutoMQ team](https://www.automq.com/contact) for enterprise support. The AutoMQ Enterprise Edition is compatible with Azure Blob Storage.


We recommend checking the official website for more detailed information.

It is advisable to consult the [Policy](https://docs.oracle.com/en-us/iaas/Content/Security/Reference/objectstorage_security.htm#iam-policies), [Detailed Policy](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/objectstoragepolicyreference.htm#Details), and [Endpoint & Region](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/s3compatibleapi.htm#usingAPI) links, and review OCI documentation for more detailed configuration instructions on IAM and Object Storage.

```

Allow group 'AutoMQ PoC' to manage objects in tenancy where any {target.bucket.name='automq-data', target.bucket.name='automq-ops'}

```


To deploy AutoMQ in other public cloud environments, make sure that the cloud provider's object storage service is compatible with the S3 protocol. You can contact the AutoMQ team via [this form](https://www.automq.com/contact) to obtain the necessary assistance and best practices.


### Storage Software Configuration

If you wish to deploy AutoMQ in a private data center, you can also use storage software like MinIO, Ceph, or CubeFS that supports the S3 protocol to provide object storage services.




