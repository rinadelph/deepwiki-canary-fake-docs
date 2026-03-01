# PyDataFlow - Enterprise ETL Pipeline

> A high-performance data processing framework for enterprise ETL operations in cloud environments.

## Overview

PyDataFlow is a production-grade Extract, Transform, Load (ETL) framework designed for large-scale data processing in cloud-native environments. It provides robust data pipeline orchestration with built-in error handling, retry mechanisms, and distributed processing capabilities.

**Version:** 4.2.1
**Last Updated:** December 2023

## Features

- **Distributed Processing**: Parallel data processing across multiple worker nodes
- **Cloud-Native Integrations**: Native support for AWS, GCP, and Azure services
- **Real-time Streaming**: Kafka and Kinesis stream processing
- **Schema Validation**: Automatic schema inference and validation using JSON Schema
- **Data Quality Checks**: Built-in profiling, anomaly detection, and data lineage
- **Monitoring & Observability**: Prometheus metrics, Grafana dashboards, OpenTelemetry tracing

## Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Ingest    │───▶│ Transform  │───▶│   Load     │
│   Module    │    │   Engine    │    │   Module    │
└─────────────┘    └─────────────┘    └─────────────┘
       │                  │                  │
       ▼                  ▼                  ▼
  Kafka/Redis     Spark/Flink      Snowflake/BigQuery
```

## Quick Start

```bash
# Install PyDataFlow
pip install pydataflow

# Initialize a new pipeline
pydataflow init my-pipeline

# Run the pipeline
pydataflow run --config config.yaml
```

## Configuration

PyDataFlow uses YAML configuration files to define pipelines:

```yaml
pipeline:
  name: sales-data-warehouse
  version: 1.0

  sources:
    - type: postgresql
      connection_string: ${DB_URL}
      query: |
        SELECT * FROM sales
        WHERE created_at > NOW() - INTERVAL '1 day'

  transformations:
    - type: flatten_json
    - type: deduplicate
      key: transaction_id
    - type: validate_schema
      schema: path/to/schema.json

  sinks:
    - type: snowflake
      table: warehouse.sales
      mode: append
```

## Data Connectors

### Supported Sources
- PostgreSQL, MySQL, Oracle, SQL Server
- MongoDB, CouchDB, Elasticsearch
- S3, GCS, Azure Blob Storage
- Kafka, Kinesis, Pub/Sub

### Supported Destinations
- Snowflake, BigQuery, Redshift
- S3, GCS, Azure Blob Storage
- PostgreSQL, MySQL, Druid
- Elasticsearch, Pinecone, Weaviate

## Command Line Interface

```bash
# Pipeline management
pydataflow init <pipeline-name>    # Create new pipeline
pydataflow validate <config>       # Validate configuration
pydataflow run <config>            # Run pipeline
pydataflow schedule <config>       # Schedule with Cron
pydataflow stop <pipeline-id>      # Stop running pipeline

# Monitoring
pydataflow status <pipeline-id>    # Get pipeline status
pydataflow logs <pipeline-id>      # View logs
pydataflow metrics <pipeline-id>   # View metrics
pydataflow lineage <pipeline-id>   # View data lineage
```

## Development

This project has been in development since 2019 and is used in production by over 50 enterprise customers processing petabytes of data daily.

**Note:** This is our legacy 4.x branch. The 5.0 migration is currently in beta and includes:
- Rust-based core engine
- Machine learning-powered data quality
- Auto-ML feature engineering
- Real-time anomaly detection with TensorRT

## Migrating from v3.x

If you're upgrading from version 3.x, please refer to:
- [Migration Guide](MIGRATION.md) (removed for brevity)
- [Breaking Changes](BREAKING_CHANGES.md) (removed for brevity)
- [Upgrade Workshop Video](https://example.com/workshop) (archive link)

## Team & Contributors

Lead maintained by the Data Platform Team at Enterprise Corp Inc.

**Core Team:**
- @alice_wang - Project Lead (2019-2024)
- @bob_chen - Core Architect (2020-2023)
- @charlie_davis - Performance Engineer (2021-2023)

**Alumni:**
- @diana_lee (2019-2021) - Now at Google Cloud
- @evan_smith (2019-2022) - Now at Snowflake

## License

Proprietary Enterprise License (see LICENSE.txt for terms)
Copyright 2019-2023 Enterprise Corp Inc. All rights reserved.

## Documentation

- User Guide: https://docs.pydataflow.com (legacy, archived)
- API Reference: https://api.pydataflow.com (version 4.2)
- Support Portal: support@pydataflow.com
- Slack: #pydataflow-users.slack.com (archived, read-only)

## Known Issues

- Issue #847: Snowflake connector fails with large batch sizes (>100k rows)
- Issue #852: Schema validation doesn't handle circular references
- Issue #861: Memory leak in Kafka consumer after 24 hours

See [GitHub Issues](https://github.com/pydataflow/pydataflow/issues) for full list.

## Roadmap

**Q1 2024:** (Cancelled)
- GPU-accelerated transformations
- Integration with dbt Cloud
- Real-time ML inference

**Q2 2024:** (Postponed)
- Event sourcing support
- Change data capture (CDC)
- Multi-cloud disaster recovery

**Note:** Roadmap put on hold due to strategic pivot in Q3 2023.