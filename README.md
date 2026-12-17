# AI-ML-Notes
My AI/ML learning journey, technical concepts, interview preparation and practical examples.

Data warehouse

* It is a centralised repository used to save large amount of integrated, historical data collected from multiple sources. 
* It is primarily used for reporting, analytics and business decision making.

Example - uber

Ubers data warehouse may contain

* Customer data
* Driver data
* Ride booking data
* Payment data
* Cancellation data
* Revenue data

Data mart

* Data mart is a smaller focussed data repository designed for a specific department in data warehouse or can be directly bulit  from sources.

Example - uber

* Finance data mart - revenue, payments, refunds
* Customer data mart - customer details, ride history, offers
* Driver data mart - driver earnings, ratings, completed rides

Types of data marts

* Dependent data mart - receives data from data warehouse
* Independent data mart - directly from sources
* Hybrid data mart - from both data warehouse and direct sources

Multiple data sources — etl/elt — data warehouse — finance data mart, customer data mart, driver data mart

Which comes first data warehouse or data mart?

It depends on the data warehouse design approach

Top-down approach (inmon) - data warehouse — data marts

Bottom-up approach (Kimball) - data marts — integrated data warehouse

OLTP vs OLAP

OLTP (Online transaction processing)

* They are designed for handling real time, day to day business transactions
* They primarily deal with current data.

Examples
* Withdrawing money from atm
* Placing an online order
* Booking a flight ticket

OLAP (Online analytical processing)

* They are designed to perform historical analysis, complex queries, reporting on large volumes of data

Examples
* Creating power bi dashboards
* Analysing monthly sales
* comparing yearly performance of business
* Calculating  revenue for the last five years

Normalization vs denormalization

Normalization 

* it is a database technique used to divide a large table into multiple smaller tables to reduce data redundancy (duplication) and improve data integrity.
* It is used in OLTP systems.

Denormalization  

* It is a database technique used to intentionally combine related data to reduce joins and improve read and analytical query performance.
* It is used in OLAP systems.

Data Architecture

Data Source Layer
Data source layer is where the data originates from multiple sources.

There are three types of data

Structured data
* data is organised into predefined rows and columns
* Sql databases, relational tables, csv, excel
Semi-structured data
* Data with some structure but flexible schemas
* Json, xml
Unstructured data
* Data without a predefined tabular structure
* Audio, images, videos, pdf, emails

Data Ingestion layer
Data ingestion is the process of collecting data from multiple sources and moving it into the target systems using data pipelines.

Types of data ingestion

Batch Ingestion
* Data is collected at scheduled intervals like hourly, daily or weekly.
* Example - daily sales report
* Tools - azure data factory, aws glue

Streaming ingestion
* Data is collected continuously, real time data processing.
* Example - live uber gps tracking
* Tools - apache kafka

Etl and Elt
Etl and elt are two approaches used to integrate and process the data. The main difference is when and where the transformation happens.

ETL - Extract, Transform and Load
ELT - Extract, Load and Transform

Bronze, Silver and Gold Layers

Data sources —— data ingestion —— bronze layer (raw data) —— cleaning and validation —— silver layer (cleaned data) —— transformations —- gold layer (business ready) —— power bi/tableau ——business insights

Bronze Layer
Stores raw data which is received from the source systems

Data quality issues
* Duplicate values
* Null values
* Inconsistent date formats
* Inconsistent capitalization

Silver layer
It contains cleaned, validated and standardised data obtained from bronze layer

Activities
* Remove duplicate records
* Handle missing or null values
* Standardize date formats
* Perform data type conversions
* Validate records

Gold layer
It contains business ready data prepared according to business requirements

Activities
* Apply business logic
* Perform aggregations
* Calculate business metrics
* Prepare for power bi dashboards

Data Consumption Layer
In this layer the processed data is accessed by the end users, applications and analytical tools.

Examples
* Power BI dashboards.
* Tableau reports
* Business intelligence applications
* Business reports.
* Ml models
* Data science applications

Orchestration Layer

Orchestration
Orchestration is the the process of automating, scheduling, coordinating and monitoring different activities in a data pipeline in order to ensure they execute in the correct order and at the right time.


