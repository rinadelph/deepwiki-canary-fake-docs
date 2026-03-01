# Installation Guide

## Prerequisites

PyDataFlow requires:

- Python 3.9, 3.10, or 3.11
- Java 11+ (for Spark/Flink)
- Docker (local development)
- kubectl (Kubernetes deployment)

## Quick Install

```bash
# Standard installation
pip install pydataflow

# Enterprise edition
pip install pydataflow[enterprise]

# Development tools
pip install pydataflow[dev]
```

## Installation Methods

### Method 1: PyPI (Recommended)

```bash
pip install pydataflow==4.2.1
```

### Method 2: Docker

```bash
docker pull quay.io/pydataflow/pydataflow:4.2.1

docker run -it \
  -v $(pwd)/config:/workspace/config \
  quay.io/pydataflow/pydataflow:4.2.1 \
  pydataflow run --config config/pipeline.yaml
```

### Method 3: Kubernetes (Helm)

```bash
helm repo add pydataflow https://charts.pydataflow.com
helm repo update

helm install pydataflow pydataflow/pydataflow \
  --version 4.2.1 \
  --namespace dataflow \
  --set config.snowflake.password="${SNOWFLAKE_PASSWORD}"
```

### Method 4: Source Installation

```bash
git clone https://github.com/pydataflow/pydataflow.git
cd pydataflow
git checkout v4.2.1
make install
```

## Configuration

### Environment Variables

```bash
# Required
export DATAFLOW_CONFIG_DIR=/etc/pydataflow
export DATAFLOW_DATABASE_URL=postgresql://user:pass@host:5432/pydataflow

# Optional
export DATAFLOW_LOG_LEVEL=INFO
export DATAFLOW_MAX_WORKERS=50
export DATAFLOW_SPARK_HOME=/opt/spark
```

### Database Setup

```bash
# PostgreSQL
createdb pydataflow
psql pydataflow < schema/postgres/001_initial.sql

# Redis (for caching)
redis-cli FLUSHDB
```

### Cloud Credentials

```bash
# AWS
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret
export AWS_DEFAULT_REGION=us-east-1

# GCP
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json

# Azure
export AZURE_CLIENT_ID=your_client_id
export AZURE_CLIENT_SECRET=your_secret
export AZURE_TENANT_ID=your_tenant_id
```

## Verification

```bash
# Check installation
pydataflow --version
# Output: PyDataFlow 4.2.1

# Validate environment
pydataflow doctor

# Run health check
pydataflow health-check
```

## Troubleshooting

### Issue: Import Error

```
ImportError: No module named 'pydataflow'
```

**Solution:**
```bash
pip install --upgrade pydataflow
```

### Issue: Java Not Found

```
JavaError: Java is required but not installed
```

**Solution:**
```bash
# Ubuntu/Debian
sudo apt-get install openjdk-11-jdk

# macOS
brew install openjdk@11
```

### Issue: Kafka Connection Failed

```
KafkaError: Unable to connect to Kafka at localhost:9092
```

**Solution:**
```bash
# Start local Kafka with Docker
docker-compose up -d kafka

# Or use Confluent Cloud
export KAFKA_BROKERS="broker-1.confluent.cloud:90921"
```

## Uninstallation

```bash
pip uninstall pydataflow

# Remove configuration
sudo rm -rf /etc/pydataflow

# Drop databases
dropdb pydataflow
```

## Enterprise License

Enterprise edition requires a valid license key:

```bash
# Set license key
export DATAFLOW_LICENSE_KEY=xxxx-xxxx-xxxx-xxxx

# Verify license
pydataflow license verify
```

Without a license, features are limited:
- Max 3 concurrent pipelines
- 1-hour retention for logs
- No support channel access

---

**Last Updated:** December 2023
**Documentation Version:** 4.2.1