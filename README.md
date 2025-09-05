README: Kinesis to Iceberg Streaming Glue Job
This script implements a streaming ETL job using AWS Glue, Apache Spark, and Apache Iceberg. It reads real-time data from an AWS Kinesis Data Stream, parses and transforms the data, and writes it into Iceberg tables managed in AWS Glue Catalog and stored in S3.

**Features**
    Streaming ingestion from AWS Kinesis Data Streams.
    Schema flattening and transformation using Spark DataFrame APIs.
    Automatic Iceberg table creation with configurable partitioning.
    Streaming write to Iceberg tables with checkpointing for fault tolerance.
Configurable via Glue job parameters.
Usage
**Required Glue Job Parameters**
**Parameter	Description**
    JOB_NAME	Name of the Glue job
    database_name	Glue Catalog database name
    iceberg_table_name	Comma-separated list of Iceberg table names
    warehouse_name	S3 path for Iceberg warehouse (e.g., s3://bucket/path)
    partition_column	Column to partition the Iceberg table by (optional)
    initialPositionInStream	Kinesis starting position (TRIM_HORIZON or LATEST)
    stream_name	Name of the Kinesis Data Stream
    kinesis_endpoint	Kinesis endpoint URL
    region	AWS region of the Kinesis stream
**How It Works**
    Reads streaming data from the specified Kinesis stream.
    Parses the payload using a predefined schema.
    Optionally partitions data by a specified column (e.g., Trade_Date).
    Creates Iceberg tables if they do not exist.
    Writes streaming data into Iceberg tables in append mode.
    Manages checkpoints for exactly-once processing.
**Requirements**
    AWS Glue 3.0+ (with Spark 3.x)
    AWS Glue Catalog and S3 access
    Kinesis Data Stream with records in JSON format
    Required IAM permissions for Glue, S3, and Kinesis
**Customization**
    Update the schema in _read_data if your Kinesis payload changes.
    Adjust Iceberg table properties in _create_table_if_not_exists as needed.
**Logging**
    The script uses Python logging to provide detailed job progress and error information.
