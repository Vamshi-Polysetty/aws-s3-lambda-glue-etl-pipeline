# 🚀 Event-Driven AWS ETL Pipeline (S3 → Lambda → Glue → S3)
---
# 📌 Project Overview

This project demonstrates an event-driven ETL pipeline using AWS services.
When a nested JSON file is uploaded to a Source S3 bucket, an AWS Lambda function is triggered, which invokes an AWS Glue ETL job. The Glue job (written in PySpark) flattens the JSON structure and writes the output as a CSV file into a Destination S3 bucket.

This pipeline automates data transformation without requiring manual intervention, ensuring a scalable and serverless data processing solution.

---

# 🏗️ Architecture

Workflow:

JSON file is uploaded to Source S3 bucket.

Lambda function (triggered by S3 event) invokes the Glue job.

Glue ETL job (PySpark) flattens nested JSON data.

Flattened CSV output is written to Destination S3 bucket.

---

# ⚙️ Tech Stack

AWS Services:

Amazon S3 (Storage)

AWS Lambda (Serverless compute trigger)

AWS Glue (ETL with PySpark)

IAM (Permissions & Roles)

CloudWatch (Monitoring & Logs)

Programming: Python, PySpark

Data Format: JSON → CSV

---
```
## 📂 Repository Structure  

aws-s3-lambda-glue-pipeline/
│── README.md # Project documentation
│
│── lambda_function/
│ └── lambda_handler.py # AWS Lambda function code
│
│── glue_job/
│ └── glue_etl_job.py # Glue ETL PySpark script
│
│── input_data/
│ └── b.json # Example nested JSON input
│
│── output/
│ └── b.csv # Example flattened CSV output
```
---

# 📜 Lambda Function

Located at: lambda_function/lambda_handler.py

Triggered by S3 upload event.

Extracts file_name and bucket_name from the event.

Starts the Glue job with parameters.

---

# 📜 Glue ETL Job (PySpark)

Located at: glue_job/glue_etl_job.py

Reads nested JSON from Source S3 bucket.

Recursively flattens JSON using PySpark (explode, StructType handling).

Writes the transformed data as a CSV file into Destination S3 bucket.

---

# 🔧 Setup Instructions  

1. **Create S3 Buckets**  
   - `source-bucket-name` → for input JSON files  
   - `destination-bucket-name` → for flattened CSV output  

2. **Create IAM Roles**  
   - **Lambda Role** → Full access to S3, Glue, CloudWatch  
   - **Glue Role** → Access to S3 and CloudWatch  

3. **Deploy Lambda Function**  
   - Upload `lambda_handler.py`  
   - Attach the Lambda IAM role  
   - Configure S3 bucket event trigger (PUT event)  

4. **Create Glue Job**  
   - Upload `glue_etl_job.py`  
   - Attach the Glue IAM role  
   - Set Job Parameters (`--VAL1` for file name, `--VAL2` for bucket name)  

5. **Run the Pipeline**  
   - Upload a JSON file into the **Source S3 bucket**  
   - **Lambda** triggers → Glue ETL job runs  
   - Flattened CSV is stored in the **Destination S3 bucket**  
