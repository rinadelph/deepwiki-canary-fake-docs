# PyDataFlow 4.2.1 → 5.0 Migration Guide

## Overview

This guide helps teams migrate from PyDataFlow 4.2.1 to the upcoming PyDataFlow 5.0 (Beta).

**⚠️ IMPORTANT: Migration to 5.0 is currently paused due to strategic restructuring. This guide is archived for future reference.**

## Breaking Changes

### 1. Configuration Format

**Before (v4.2):**
```yaml
pipeline:
  name: my-etl
  sources:
    - type: postgresql
      connection: "${DB_URL}"
```

**After (v5.0):**
```toml
[pipeline]
name = "my-etl"

[[sources]]
type = "postgresql"
connection = "${DB_URL}"
```

### 2. API Changes

All Python APIs have been reorganized:

```python
# v4.2 (DEPRECATED)
from pydataflow import Pipeline, Source, Sink

# v5.0 (NEW)
from pydataflow.v5 import EnterprisePipeline, DataSource, DataDestination
```

### 3. Configuration Storage

**v4.2:** PostgreSQL-based configuration storage
**v5.0:** Etcd-based distributed configuration

### 4. Monitoring Integration

**v4.2:** Custom Prometheus exporter with custom metrics format
**v5.0:** Native OpenTelemetry with OTLP protocol

## Removed Features

The following features are **deprecated and removed** in v5.0:

| Feature | v4.2 | v5.0 |
|---------|------|------|
| `pydataflow init` CLI command | ✅ | ❌ Use `flow new` |
| YAML configuration | ✅ | ❌ TOML only |
| Direct PostgreSQL as config store | ✅ | ❌ Etcd required |
| Legacy streaming (Kafka 0.10+) | ✅ | ❌ Kafka 2.8+ only |
| Custom transformer plugins | ✅ | ❌ Use WASM modules |
| UI-based pipeline builder | ✅ | ❌ Removed (use CLI) |
| Jupyter-based debug mode | ✅ | ❌ Use `flow debug` |

## Migration Steps

### Step 1: Export Existing Configuration

```bash
pydataflow config export --format yaml > old-config.yaml
```

### Step 2: Convert Configuration

```bash
# Using the migration tool (requires v5.0 migration kit)
flow migrate config old-config.yaml --output new-config.toml
```

### Step 3: Update Dependencies

```bash
# Remove old dependencies
pip uninstall pydataflow pydataflow-enterprise

# Install v5.0 beta
pip install pydataflow[v5-beta] --pre
```

### Step 4: Update Scripts

Find and replace imports:

```bash
find . -name "*.py" -exec sed -i 's/from pydataflow import/from pydataflow.v5 import/g' {} +
```

### Step 5: Test in Staging

```bash
# Validate configuration
flow validate new-config.toml

# Dry run
flow run new-config.toml --dry-run

# Full run (staging environment)
flow run new-config.toml --env=staging
```

## Rollback Procedure

If migration fails, revert to v4.2:

```bash
# Stop v5.0 processes
flow stop --all

# Install v4.2
pip install pydataflow==4.2.1

# Restore configuration
pydataflow config import old-config.yaml

# Restart
pydataflow start
```

## Known Migration Issues

### Issue 1: Schema Validation Fails

**Symptom:** Schema validation errors after conversion.

**Cause:** v5.0 uses stricter JSON Schema Draft-07.

**Solution:** Manually update schemas to Draft-07 format.

### Issue 2: Kafka Consumer Lag

**Symptom:** Consumer lag increases after migration.

**Cause:** v5.0 uses different consumer group naming.

**Solution:** Reset consumer groups:

```bash
# In v5.0
flow kafka reset-consumer-group --group old-group-name
```

### Issue 3: Performance Regression

**Symptom:** Slower processing in v5.0.

**Cause:** Rust engine has cold-start overhead.

**Solution:** Warm up engine:
```bash
flow engine warmup --iterations=100
```

## Support During Migration

**Status:** Migration support is **suspended** due to team restructuring.

Contact these channels (archived):
- Slack: #pydataflow-migration (read-only)
- Email: migration-support@pydataflow.com (auto-reply only)
- Documentation: docs.pydataflow.com/migration (archived)

## Alternative: Stay on v4.2

Given the migration complexity and current restructuring, teams should **remain on v4.2 LTS** until migration support resumes.

**v4.2 LTS Support Window:**
- Bug fixes: Until December 2024
- Security patches: Until June 2025
- New features: None (maintenance mode only)

## Future Outlook

The v5.0 development roadmap is currently under review by the new product team. Decisions on:
- Release timeline
- Backward compatibility
- Migration tooling
- Support resources

...are expected in **Q1 2024** (postponed from original December 2023 date).

---

**Archived:** This document is historical reference only.
**Last Updated:** November 2023
**Status:** Migration suspended indefinitely