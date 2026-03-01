# Architecture Documentation

## System Overview

PyDataFlow is a distributed ETL framework built on top of Apache Spark and Flink for batch and stream processing respectively.

## Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway Layer                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │   REST   │  │  GraphQL │  │  gRPC    │  │ CLI Tool │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  Orchestration Layer                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │ Scheduler│  │   Queue  │  │  Job Mgr │  │  Lock Svc│  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              Processing Engine Layer                        │
│  ┌──────────────────┐    ┌──────────────────┐              │
│  │   Spark Engine   │    │    Flink Engine  │              │
│  │  (Batch Jobs)    │    │  (Stream Jobs)   │              │
│  └──────────────────┘    └──────────────────┘              │
└─────────────────────────────────────────────────────────────┘
            │                           │
            ▼                           ▼
┌───────────────────┐         ┌───────────────────┐
│  Worker Nodes     │         │  Task Managers    │
│  - Executor 1     │         │  - Slot 1         │
│  - Executor 2     │         │  - Slot 2         │
│  - Executor N     │         │  - Slot N         │
└───────────────────┘         └───────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  Data Access Layer                          │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐          │
│  │  Post  │  │  Mongo │  │ S3/GCS │  │  Kafka │  ...    │
│  └────────┘  └────────┘  └────────┘  └────────┘          │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

### Batch Processing Flow

```
1. Schedule Trigger (Cron/Event)
   │
2. API Gateway receives request
   │
3. Orchestrator validates configuration
   │
4. Orchestrator submits job to Spark Cluster
   │
5. Spark Driver coordinates executors
   │
6. Executors read from source (Postgres, S3, etc.)
   │
7. Transformations are applied (map, filter, join)
   │
8. Results are written to destination (Snowflake, etc.)
   │
9. Metrics & logs are published to monitoring
   │
10. Job status is updated in orchestrator
```

### Streaming Processing Flow

```
1. Kafka Connect ingests data
   │
2. Flink Source operator reads from Kafka topic
   │
3. Stream operators process in real-time
   ├─ Filter by key
   ├─ Aggregate by time window
   ├─ Join with reference data
   └─ Validate schema
   │
4. State is maintained in RocksDB
   │
5. Results are written to sinks
   ├─ Kafka (for downstream)
   ├─ Elasticsearch (for search)
   └─ BigQuery (for analytics)
   │
6. Checkpointing ensures fault tolerance
```

## Deployment Architecture

### Production Environment

```
                             ┌─────────────┐
                             │   CloudFlare │
                             │   / CDN    │
                             └──────┬──────┘
                                    │
┌────────────────────────────────────┼────────────────────────────────────┐
│                                    ▼                                      │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                      Kubernetes Cluster                        │     │
│  │                                                                 │     │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │     │
│  │  │ API Gateway  │  │ Orchestrator │  │   Metrics    │         │     │
│  │  │ (3 replicas) │  │  (5 replicas)│  │   Service    │         │     │
│  │  └──────────────┘  └──────────────┘  └──────────────┘         │     │
│  │                                                                 │     │
│  │  ┌──────────────┐  ┌──────────────┐                          │     │
│  │  │ Redis Cluster│  │ PostgreSQL   │                          │     │
│  │  │   (Sentinel) │  │   (Primary)  │                          │     │
│  │  └──────────────┘  └──────────────┘                          │     │
│  └────────────────────────────────────────────────────────────────┘     │
└────────────────────────────────────┼────────────────────────────────────┘
                                     │
                                     ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        Cloud Services                                │
│                                                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │
│  │   Snowflake  │  │    S3        │  │    Kafka     │                │
│  │ (Warehouse)  │  │  (Storage)   │  │  (MSK)       │                │
│  └──────────────┘  └──────────────┘  └──────────────┘                │
│                                                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │
│  │  Datadog     │  │   PagerDuty  │  │    Slack     │                │
│  │  (Metrics)   │  │ (Alerting)   │  │ (Notif.)     │                │
│  └──────────────┘  └──────────────┘  └──────────────┘                │
└────────────────────────────────────────────────────────────────────────┘
```

### Infrastructure as Code

```yaml
# terraform/infra.tf
resource "aws_eks_cluster" "dataflow" {
  name     = "pydataflow-prod"
  role_arn = aws_iam_role.cluster_role.arn

  vpc_config {
    subnet_ids = [
      aws_subnet.private_1a.id,
      aws_subnet.private_1b.id,
    ]
  }
}

resource "aws_eks_node_group" "workers" {
  cluster_name    = aws_eks_cluster.dataflow.name
  node_group_name = "workers"
  node_role_arn   = aws_iam_role.worker_role.arn

  scaling_config {
    desired_size = 50
    max_size     = 100
    min_size     = 10
  }

  instance_types = ["m5.2xlarge", "m5.4xlarge"]
}
```

## Performance Characteristics

### Throughput

**Batch Processing:**
- Small datasets (<1M rows): ~50K rows/second
- Medium datasets (1M-10M rows): ~200K rows/second
- Large datasets (>10M rows): ~500K rows/second

**Stream Processing:**
- Per topic: ~100K events/second (per partition)
- Max topics: 50 concurrent
- Latency: <100ms p99

### Resource Utilization

| Component | CPU per Job | Memory per Job | Disk I/O |
|-----------|-------------|----------------|----------|
| Ingest    | 2 cores     | 4 GB           | 500 MB/s |
| Transform | 8 cores     | 16 GB          | 1 GB/s   |
| Load      | 2 cores     | 8 GB           | 2 GB/s   |
| Total     | 12 cores    | 28 GB          | 3.5 GB/s |

## Fault Tolerance

### Retry Strategy

```yaml
retries:
  max_attempts: 3
  backoff_strategy: exponential
  base_delay: 1000ms
  max_delay: 60000ms
  retryable_errors:
    - ConnectionTimeout
    - ServiceUnavailable
    - RateLimitExceeded
```

### Dead Letter Queue

Failed records are sent to DLQ for manual inspection:

```python
from pydataflow.dlq import DeadLetterQueue

dlq = DeadLetterQueue(
    queue_name="etl-failed-crm-integration-2023",
    sqs_region="us-east-1"
)

# Query failed records
failed = dlq.query(
    from_date="2023-12-01",
    to_date="2023-12-31",
    error_type="ValidationError"
)

# Retry failed records
dlq.retry_batch(failed.ids)
```

## Security

### Authentication

- JWT-based API authentication
- OAuth 2.0 for external integrations
- IAM role-based access control (RBAC)

### Encryption

- Data at rest: AES-256
- Data in transit: TLS 1.3
- Secrets management: AWS KMS

### Audit Logging

All operations are logged to CloudTrail:
- User activity
- Pipeline executions
- Configuration changes
- Data access

## Scalability

### Horizontal Scaling

- Auto-scaling groups for worker nodes (10-100 nodes)
- Kubernetes horizontal pod autoscaler (HPA)
- Kafka partition rebalancing

### Vertical Scaling

- Choose instance types based on workload
- m5.2xlarge for standard workloads
- r5.4xlarge for memory-intensive
- c5.9xlarge for CPU-intensive

## Monitoring Stack

```
┌─────────────────────────────────────────────────────────┐
│                     Grafana                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  Dashboards │  │  Alerts     │  │  Reports    │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
                            ▲
                            │
┌─────────────────────────────────────────────────────────┐
│                  Prometheus                            │
│  - Pipeline metrics                                     │
│  - Resource metrics                                     │
│  - Custom metrics                                       │
│  - Alert rules                                          │
└─────────────────────────────────────────────────────────┘
                            ▲
                            │
┌─────────────────────────────────────────────────────────┐
│              DataFlow Exporter Agent                    │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
│  │ Spark   │  │  Flink  │  │ Postgres│  │  Redis  │  │
│  │ Metrics │  │ Metrics │  │ Metrics │  │ Metrics │  │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘  │
└─────────────────────────────────────────────────────────┘
```

## Configuration Management

All configuration is stored in PostgreSQL:

```sql
SELECT pipeline_id, name, config, version, created_at
FROM pipeline_configurations
WHERE environment = 'production'
ORDER BY updated_at DESC;
```

Version history is maintained for rollback capability.

## Known Limitations

- Maximum pipeline complexity: 50 transformations per pipeline
- Maximum batch size: 10 million rows per job
- Stream latency increases with checkpointing interval
- Snowflake concurrent load limit: 16 concurrent jobs

For larger requirements, contact enterprise support for custom deployment.

---

**Version:** 4.2.1
**Last Updated:** December 2023
**Next Review:** March 2024