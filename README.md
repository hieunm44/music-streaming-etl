# Music Streaming ETL

## Overview
This repo implements an ETL pipeline that periodically extracts data from a music streaming service (fake generated data), then transforms and loads data into a data warehouse. Finally, a BI dashboard is created for analytics. The whole process is implemented on GCP services.

## Built With
- **Infrastructure**: GCP, docker
- **Data Generator**: Eventsim
- **Data Streaming**: Kafka
- **Data Pipeline**: Apache Airflow
- **Data Processing**: Spark Streaming, dbt
- **Data Lake**: Google Cloud Storage
- **Data Warehouse**: Google BigQuery
- **BI Tool**: Looker Studio

## Data Flow
### 1. Data Generation
Eventsim generates fake streaming data from a subset of 10,000 songs in [Million Song Dataset](http://millionsongdataset.com/). The generated data is produced into 4 Kafka topics: `auth_events, listen_events, page_view_events, status_change_events`

### 2. Data Staging
Spark continuously reads data from Kafka topics, does some basic processing, and every two minutes it writes staged data into the data lake in `parquet` format.

### 3. Data Transformation
Every one hour, dbt reads data in the data lake and transforms them in to fact and dim tables, including: `fact_streams, dim_artists, dim_datetime, dim_location, dim_songs, dim_users`.

## Usage
Follow the steps in file `Tutorial.ipynb`. If you don't want to run the pipeline on GCP, you can run it on local machine by following the tutorial in folder `local_run`.