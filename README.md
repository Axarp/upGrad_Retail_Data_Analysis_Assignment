# Retail Data Analysis – Real-Time Order Processing & KPI Analytics

## Project Overview

This project focuses on building a **real-time retail order processing and analytics pipeline** using Apache Kafka, PySpark Structured Streaming, and Hadoop Distributed File System (HDFS).

The system processes retail order and return transactions, transforms incoming JSON data, calculates important business KPIs, and stores aggregated results in HDFS for further analysis and reporting.

The project was completed as a group assignment as part of the UpGrad learning program.

## Project Objectives

- Process retail transactions in real time.
- Ingest streaming order data through Apache Kafka.
- Use PySpark Structured Streaming for data transformation.
- Calculate sales, transaction, and return-related KPIs.
- Generate time-based and country-based aggregations.
- Store processed KPI data in HDFS for downstream analytics.

## System Architecture

**Data Flow:**

`Order Invoice Generator → Apache Kafka → PySpark Order Intelligence System → HDFS → BI Dashboard Layer`

### Architecture Components

1. **Order Invoice Generator:** Represents the source of retail order and return transaction data.
2. **Apache Kafka:** Acts as the messaging layer for streaming transaction data.
3. **PySpark Structured Streaming:** Reads, parses, transforms, and processes incoming JSON records.
4. **HDFS:** Stores aggregated KPI outputs in JSON format.
5. **BI Dashboard Layer:** Tableau or Power BI can be used for further visualization and reporting.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing logic and custom functions |
| Apache Kafka | Real-time data ingestion |
| PySpark | Distributed data processing |
| Spark Structured Streaming | Stream processing |
| Spark SQL | Data transformation and aggregation |
| JSON | Transaction data format |
| Hadoop HDFS | Distributed storage |
| Tableau / Power BI | Downstream visualization layer |

## Data Processing Workflow

### 1. Kafka Data Ingestion

The application reads incoming transaction messages from the Kafka topic:

`real-time-project`

The messages are received in JSON format and parsed using a predefined Spark schema.

### 2. Data Schema and Transformation

The transaction data contains the following fields:

- `invoice_no` – Invoice identification number
- `country` – Country associated with the transaction
- `timestamp` – Transaction timestamp
- `type` – Transaction type (ORDER or RETURN)
- `items` – Array containing product details:
  - SKU
  - Product title
  - Unit price
  - Quantity

### 3. Custom User-Defined Functions (UDFs)

Four Python UDFs are implemented to calculate transaction-level information:

| Function | Description |
|---|---|
| `calculate_total_cost` | Calculates total transaction value using unit price and quantity. Return transactions are represented with negative values. |
| `calculate_total_items` | Calculates the total quantity of items in a transaction. |
| `is_order` | Identifies whether a transaction is an order. |
| `is_return` | Identifies whether a transaction is a return. |

The transformed dataset includes additional columns such as `total_cost`, `total_items`, `is_order`, and `is_return`.

## Key Performance Indicators (KPIs)

The project calculates the following retail performance indicators:

| KPI | Calculation / Description |
|---|---|
| Total Sales Volume | Sum of `total_cost` |
| OPM | Count of `invoice_no`, as defined in the implementation |
| Rate of Return | Average of `is_return` |
| Average Transaction Size | Average of `total_cost` |

These KPIs provide insights into transaction value, transaction volume, returns, and average transaction size.

## Real-Time Aggregation

The project uses event-time windowing to aggregate transaction data.

- One-minute time windows are used for KPI aggregation.
- Watermarking is applied to handle late-arriving event data.
- Country-based aggregations are generated to analyze retail performance across different countries.
- Streaming output is configured with a one-minute processing trigger.

## HDFS Output

The aggregated KPI results are stored in HDFS in JSON format.

**Output locations:**

- Time-based KPI data: `/user/ec2-user/time_kpi`
- Country-based KPI data: `/user/ec2-user/country_kpi`

Separate checkpoint directories are configured to maintain streaming progress and support fault recovery:

- `/user/ec2-user/time_kpi_checkpoints`
- `/user/ec2-user/country_kpi_checkpoints`

## Project Highlights

- Real-time retail transaction processing.
- Kafka-based streaming data ingestion.
- PySpark-based distributed data transformation.
- Custom UDF implementation for order and return calculations.
- Event-time windowing and watermarking.
- Time-based and country-based KPI aggregation.
- HDFS storage with separate streaming checkpoints.

## Future Enhancements

- Develop an interactive Tableau or Power BI dashboard connected to the processed KPI data.
- Add advanced retail sales trend analysis.
- Implement product-level and country-level performance comparisons.
- Introduce data quality checks and error handling.
- Add automated monitoring and performance optimization.
- Expand the pipeline to support larger transaction volumes.

## Learning Outcomes

Through this project, we gained practical exposure to:

- Real-time data engineering concepts.
- Apache Kafka and streaming data ingestion.
- PySpark Structured Streaming.
- JSON schema definition and data transformation.
- KPI calculation and aggregation.
- Hadoop Distributed File System.
- Checkpointing and event-time processing.

- **Akshar Patel**


*Academic Group Project – UpGrad*

*Focus: Real-Time Retail Data Processing and KPI Analytics*
