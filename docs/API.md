# PyDataFlow API Reference

## Overview

This document describes the comprehensive API for PyDataFlow 4.2.1 Enterprise Edition.

## Core Modules

### `pydataflow.ingest`

The ingest module handles data extraction from various sources.

```python
from pydataflow.ingest import PostgresSource, KafkaSource

# PostgreSQL source
source = PostgresSource(
    connection_string="postgresql://user:pass@host:5432/db",
    query="SELECT * FROM customers",
    batch_size=1000
)

df = source.read()

# Kafka source
kafka_source = KafkaSource(
    bootstrap_servers=["kafka1:9092", "kafka2:9092"],
    topic="raw-events",
    consumer_group="etl-pipeline-1"
)

stream = kafka_source.stream_messages(max_messages=50000)
```

### `pydataflow.transform`

The transform module provides data manipulation operations.

```python
from pydataflow.transform import (
    FlattenJSON,
    Deduplicate,
    SchemaValidator,
    DataProfiler
)

# Flatten nested JSON
flat_table = FlattenJSON(nested_column="metadata").transform(df)

# Remove duplicates
deduped = Deduplicate(key="customer_id").transform(df)

# Validate against schema
validator = SchemaValidator(schema="customers_v3.json")
validated_df = validator.transform(df)

# Profile data
profiler = DataProfiler()
profile = profiler.analyze(df)
print(profile.statistics)
print(profile.quality_score)
```

### `pydataflow.load`

The load module handles data loading to destination systems.

```python
from pydataflow.load import SnowflakeSink, BigQuerySink

# Load to Snowflake
snowflake = SnowflakeSink(
    account="xy12345.us-east-1",
    warehouse="COMPUTE_WH",
    database="analytics",
    schema="public",
    table="customers",
    username="etl_user",
    password="${SNOWFLAKE_PASSWORD}"
)

snowflake.write(df, mode="append")

# Load to BigQuery
bq = BigQuerySink(
    project_id="my-analytics-project",
    dataset_id="staging",
    table_id="customers_raw"
)

bq.write(df, mode="truncate")
```

## Pipeline Configuration

### Creating a Pipeline

```python
from pydataflow import Pipeline, Config

config = Config.load("pipeline.yaml")

pipeline = Pipeline(config)
pipeline.validate()

# Execute pipeline
result = pipeline.run()

# Or run asynchronously
job = pipeline.run_async()
job_id = job.id

# Monitor job
status = Pipeline.get_job_status(job_id)
while not status.is_complete():
    status = Pipeline.get_job_status(job_id)
    time.sleep(5)

result = Pipeline.get_job_result(job_id)
```

### Configuration Schema

```yaml
# pipeline.yaml
pipeline:
  name: enterprise-etl
  version: 4.2.1
  environment: production

  # Schedule with Cron expression
  schedule: "0 2 * * *"  # Daily at 2 AM

  # Error handling
  error_handling:
    retries: 3
    retry_delay_seconds: 60
    dead_letter_queue: true
    on_failure: notify_slack

  # Resource limits
  resources:
    max_workers: 50
    memory_limit_gb: 64
    cpu_limit_cores: 16

  # Data quality
  quality:
    enable_profiling: true
    min_quality_score: 0.85
    fail_on_anomalies: false
```

## Monitoring APIs

### Metrics API

```python
from pydataflow.monitoring import MetricsClient

client = MetricsClient(
    endpoint="https://metrics.pydataflow.com/api/v1",
    api_key="${METRICS_API_KEY}"
)

# Get pipeline metrics
metrics = client.get_pipeline_metrics(pipeline_id="etl-123")

print(f"Records processed: {metrics.records_processed}")
print(f"Processing time: {metrics.duration_seconds}")
print(f"Memory usage: {metrics.memory_mb} MB")
```

### Logs API

```python
from pydataflow.monitoring import LogsClient

logs_client = LogsClient(api_key="${LOGS_API_KEY}")

# Stream logs
for log_entry in logs_client.stream_logs(job_id="job-456"):
    print(f"[{log_entry.timestamp}] {log_entry.level}: {log_entry.message}")
```

## Data Lineage API

```python
from pydataflow.lineage import LineageTracker

tracker = LineageTracker(pipeline_id="etl-123")

# Get upstream sources
sources = tracker.get_upstream(table="warehouse.customers")
print(sources)  # ['postgres.public.customers', 'kafka.raw-events']

# Get downstream consumers
consumers = tracker.get_downstream(table="warehouse.customers")
print(consumers)  # ['dashboard.powerbi.customers', 'ml.features.training']

# Visualize lineage
graph = tracker.visualize(format="mermaid")
print(graph)
```

## Error Handling

### Custom Exception Types

```python
from pydataflow.exceptions import (
    PipelineValidationError,
    DataQualityError,
    SourceConnectionError,
    DestinationWriteError
)

try:
    pipeline.run()
except DataQualityError as e:
    # Handle data quality failures
    print(f"Quality score: {e.quality_score}")
    print(f"Anomalies: {e.anomalies}")
except SourceConnectionError:
    # Handle connection failures
    pipeline.retry()
except PipelineValidationError as e:
    print(f"Validation failed: {e.errors}")
```

## Performance Optimization

### Batch Processing Tuning

```python
# Optimize for large datasets
config = Config({
    "batch_size": 50000,
    "parallel_workers": 20,
    "max_memory_gb": 128
})
```

### Streaming Processing

```python
from pydataflow.streaming import StreamProcessor

processor = StreamProcessor(
    source=kafka_source,
    window_size_seconds=60
)

# Process stream in real-time
processor.process_async(
    handler=lambda record: transform_record(record),
    output_topic=kafka_sink
)
```

## Deprecated API (v3.x)

The following APIs are deprecated and will be removed in v5.0:

```python
# DO NOT USE - Deprecated
from pydataflow.legacy import DataSource  # Use Source instead
from pydataflow.legacy import DataSink    # Use Sink instead
from pydataflow.legacy import Pipeline   # Use EnterprisePipeline instead
```

## Version History

- **4.2.1** (Dec 2023): Bug fixes for Snowflake connector
- **4.2.0** (Nov 2023): Added GCS support, improved memory management
- **4.1.0** (Oct 2023): Kafka streaming enhancements
- **4.0.0** (Aug 2023): Major rewrite - breaking changes
- **3.5.0** (Jun 2023): Last v3.x release
- **3.0.0** (Jan 2022): Enterprise edition launch

## Support

For API issues, contact: api-support@pydataflow.com
For enterprise support, contact: enterprise@pydataflow.com