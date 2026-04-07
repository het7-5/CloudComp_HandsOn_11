# CloudComp_HandsOn_11

## Hands-on L11: AWS Core Services (S3, Glue, CloudWatch, Athena)

### Overview

This repository documents the Hands-on L11 exercise using AWS Core Services: Amazon S3, AWS Glue, Amazon CloudWatch, and Amazon Athena. The goal was to load an e-commerce sales dataset into S3, run a Glue crawler to discover schema, and then query the resulting data using Athena.

### Dataset

- Source: Kaggle - Unlock Profits with E-Commerce Sales Data
- URL: https://www.kaggle.com/datasets/thedevastator/unlock-profits-with-e-commerce-sales-data
- File format: CSV

### AWS Services Used

- Amazon S3: raw data storage and output/processed storage
- AWS IAM: role creation for Glue crawler access to S3 and Glue
- AWS Glue: crawler creation and schema discovery
- Amazon CloudWatch: monitor Glue crawler execution status
- Amazon Athena: run SQL queries against the crawled Glue data catalog

### Workflow

1. Configure Amazon S3 buckets to load raw data and store processed data.
2. Create an IAM role with the necessary S3 and Glue permissions for the crawler.
3. Create and configure a Glue crawler in Glue Studio to auto-load the raw data into tables.
4. Run the Glue crawler and monitor its execution status in CloudWatch.
5. Open the Athena editor and query the crawled database.

## Detailed Task Descriptions

### Task 1: Configure Amazon S3 Buckets
Two S3 buckets were created: one for storing the raw CSV dataset and another for output files from Glue and Athena operations. The raw bucket was configured to allow public read access for data ingestion, while the output bucket was set up for private access to store processed results. The e-commerce sales CSV file was uploaded to the raw bucket, ensuring the data was accessible for the Glue crawler.

### Task 2: Create IAM Role
An IAM role was established with specific permissions for S3 read/write access and Glue service operations. This role was attached to the Glue crawler to enable secure access to the S3 buckets without using root credentials. The role included policies for AmazonS3FullAccess and AWSGlueServiceRole, ensuring the crawler could read raw data and write metadata to the Glue catalog.

### Task 3: Create Glue Crawler
In AWS Glue Studio, a crawler was configured to scan the raw S3 bucket containing the CSV file. The crawler was set to detect the schema automatically, create a database table in the Glue Data Catalog, and classify the data format. Parameters included the S3 data source path, IAM role assignment, and output database name. This step prepared the data for querying by generating the necessary metadata.

### Task 4: Run Crawler and Monitor with CloudWatch
The Glue crawler was executed, and its progress was monitored using Amazon CloudWatch logs. CloudWatch provided real-time insights into the crawler's status, including start time, processing stages, and any errors encountered. Successful completion was confirmed through log entries showing schema discovery and table creation in the Glue catalog.

### Task 5: Query with Athena
Using Amazon Athena, the crawled database was queried to validate the data and extract insights. Five specific SQL queries were run against the Glue-generated table, each with a LIMIT 10 clause for result preview. Queries covered table exploration, category analysis, fulfillment metrics, sales trends, and top-selling SKUs. Results were exported as CSV files for submission.

### Athena Queries Executed

All queries were executed with `LIMIT 10` for preview results.

- Query 1 — Basic Table Exploration: retrieve the first 10 records from the crawled table.
- Query 2 — Orders by Product Category: return the count of orders per product category.
- Query 3 — Revenue and Quantity by Fulfilment Method: show total orders, units sold, and revenue per fulfilment method, excluding cancelled and pending orders, sorted by revenue.
- Query 4 — Monthly Sales Trend: calculate total orders and total revenue per month, excluding cancelled and pending orders, sorted chronologically.
- Query 5 — Top 5 Best-Selling SKUs per Category: return the top five SKUs by revenue for each category, including total units sold and rank, excluding cancelled, pending, and zero-quantity orders.

### Submission Contents

This repository includes:

- The final `README.md` with task explanation and approach.
- Screenshots of the S3 bucket setup, Glue crawler execution, Athena query execution, and query results.
- Images representing the AWS workflow across S3, Glue, Athena, and monitoring.

### Image References

- `S3.png` — Amazon S3 bucket creation or overview.
- `S3_Raw_Bucket.png` — Raw data bucket and uploaded CSV file contents.
- `Output_S3_Bucker.png` — Output/processed bucket overview.
- `IAM_Role.png` — IAM role creation with S3 and Glue permissions.
- `GlueCrawler.png` — AWS Glue crawler configuration and execution.
- `Cloud_Watch_Log.png` — CloudWatch logs monitoring Glue crawler status.
- `Query1.png` to `Query5.png` — Athena SQL queries executed.
- `Result1.png` to `Result5.png` — Athena query result screenshots.

### Notes

- The exercise demonstrates end-to-end data ingestion, schema discovery, and querying using AWS managed services.
- Screenshots provide visual confirmation of each stage, including S3 bucket setup, IAM role creation, Glue crawler progress, CloudWatch monitoring, and Athena query validation.
- All required screenshots for submission (S3 buckets, IAM role, CloudWatch, Glue crawler, Athena queries, and results) are included in the repository.


## Overview

This repository documents an AWS hands-on exercise where S3 buckets were created, AWS Glue crawler was executed, and five SQL queries were run against the discovered dataset.

## Task Summary

1. Created AWS S3 bucket(s) for raw data storage and for output/processed files.
2. Uploaded raw dataset files into the raw S3 bucket.
3. Configured and executed an AWS Glue crawler to discover schema and create the metadata table.
4. Ran five SQL queries against the crawled dataset to validate data and produce results.
5. Captured screenshots at each stage for verification.

## Images and Stages

- `S3.png` - initial S3 bucket creation or overview of S3 service.
- `S3_Raw_Bucket.png` - raw S3 bucket contents and raw data upload.
- `Output_S3_Bucker.png` - output bucket configuration or output storage review.
- `GlueCrawler.png` - AWS Glue crawler configuration and execution stage.
- `Query1.png` through `Query5.png` - the five queries executed against the crawled dataset.
- `Result1.png` through `Result5.png` - the query results and verification screenshots.

## Notes

- The task demonstrates the end-to-end flow from data ingestion in S3 to schema discovery using AWS Glue and query validation.
- Each image file corresponds to a different step in the workflow and can be used to visually verify the actions performed.

## How to Use

Open this repository in any Markdown viewer or GitHub to view the images alongside this description. The screenshots are saved in the repository root for direct reference.
