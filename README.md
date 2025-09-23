# Azure_Data_engineer_projects

#Data Pipeline for Customer Account Analysis 
3Project Objective 
The objective of this project is to design and implement a robust, end-to-end data pipeline for 
processing and analyzing customer account data using Azure cloud services. The pipeline 
includes ingesting data from a backend storage system, cleaning and transforming the data 
using Azure Databricks, and writing the data to Azure SQL Database. 
#Architecture Overview 
Technologies Used: 
 Azure Data Factory (ADF) 
 Azure Data Lake Storage (ADLS Gen2) – Bronze, Silver, and Gold Containers 
 Azure Databricks 
 Apache Spark (PySpark) 
 Azure SQL Database 
#Step-by-Step Implementation 
Step 1: Data Ingestion (Backend Storage ➝ Bronze Container) 
#Objective: Transfer raw data from the backend team's storage account to the raw (bronze) 
container in ADLS. 
 Tool: Azure Data Factory (Copy Activity) 
 Source: Backend storage account 
o accounts.csv 
o customers.csv 
o loan_payments.csv 
o loans.csv 
o transactions.csv 
 Sink: Bronze container in user’s ADLS Gen2 storage 
 Reference Dataset: Kaggle AI Bank Dataset 
