# Modern Data Architectures for Big Data I

Welcome to the **Modern Data Architectures for Big Data I** course at IE University.

This Wiki is your guide to the course: the materials for every session, the course environment setup and the hands-on labs. All materials live in the [course repository](https://github.com/ie-tech-university/modern-data-architectures-i).

## Professor
**Gustavo Martín Vela**  
AI cybersecurity, data engineering, data science and data architecture  
[gustavom@faculty.ie.edu](mailto:gustavom@faculty.ie.edu)

## Objectives
By the end of this course you will:
1. Have a **global overview of big data** and the key concepts behind it.
2. Understand the **benefits of big data** and how companies use it to improve their business.
3. **Use some of the main technologies** in the big data ecosystem and understand what they are used for.
4. Study the most common **big data architectures and platforms** used by companies.
5. Establish the **foundations for the courses** coming up next term (*Modern Data Architectures for Big Data II*).
6. Take your **first steps with Apache Spark**, the industry-leading framework for big data analytics.
7. Become familiar with the **tools used by data engineers and data scientists**.
8. Be encouraged to pursue your **own projects and initiatives** through exercises and labs.

## Getting Started
1. Check that your laptop meets the **requirements**: 16 GB RAM (8 GB might work) and at least **50 GB of free disk**.
2. Install the course environment, **OSBDET v26r1** (see [Course Environment](#course-environment-osbdet) below), following the [Course Environment guide](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-01-course-environment.md):
   * Windows laptops and Intel MacBooks: **VirtualBox** journey (amd64).
   * Apple Silicon MacBooks (M1–M4): **UTM** journey (arm64).
3. Open OSBDET's WebUI at `http://localhost:2026` and use **OSBDET's Jupyter** at `http://localhost:28888/lab`, not your local one.
4. Clone the course repository to access the session materials:
   `git clone https://github.com/ie-tech-university/modern-data-architectures-i.git`

## Course Environment: OSBDET
All labs run on **OSBDET** (Open Source Big Data Educational Toolkit), an open-source project that bundles the course's big data stack in a single virtual machine.

* **Project:** [https://github.com/raulmarinperez/osbdet](https://github.com/raulmarinperez/osbdet)
* **Version used in the course:** [v26r1, OSBDET 2026 Release 1](https://github.com/raulmarinperez/osbdet/releases/tag/v26r1): NiFi 2.7, Hadoop 3.4, Spark 3.5, Kafka 4, MinIO and JupyterLab (amd64 and arm64 builds).

Once the VM is running, open these URLs from your laptop's browser:

| Tool | URL |
|---|---|
| OSBDET WebUI (turn services on/off) | `http://localhost:2026` |
| Jupyter | `http://localhost:28888/lab` |
| NiFi UI | `http://localhost:29090` |
| HDFS UI | `http://localhost:50070` |
| Spark UI (while a job runs) | `http://localhost:24040` |
| MinIO console | `http://localhost:29001` |
| SSH | `ssh -p 2222 osbdet@localhost` |

> Hadoop (HDFS) and MinIO both use port 9000 inside the VM, so only one of them can be on at a time. The YARN UI (`http://localhost:28088`) needs a port-forwarding fix in v26r1; the labs don't need it ([details](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-01-course-environment.md)).

## Course Architecture
```mermaid
graph TD
    B1[Block I: Big Data Foundations] --> B2[Block II: Data Ingestion]
    B2 --> B3[Block III: Data Storage]
    B3 --> B4[Block IV: Data Processing]
    B4 --> W[Wrap-up: Outline, Presentations & Final Exam]

    style B1 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B2 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B3 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B4 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style W fill:#f9f9f9,stroke:#333,stroke-width:2px
```

## Course Roadmap

Each session links to its folder and materials in the course repository. The **Slides** column (▶) opens each lecture or lab deck directly in your browser, no download needed. 🧪 marks a hands-on lab.

### Block I: Big Data Foundations
| # | Session | What you'll learn | Materials | Slides |
|:-:|---|---|---|---|
| 01 | **[Big Data Primer](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-01-big-data-primer)** | Course introduction (objectives, grading, attendance, bibliography); the 4 Vs, why big data, use cases, the story of Hadoop, the big data ecosystem and big data today: cloud, storage/compute separation, lakehouses, streaming, data mesh and AI | [1.1 Introduction](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-01-big-data-primer/lecture-01-01-course-introduction.md) · [1.2 Primer](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-01-big-data-primer/lecture-01-02-big-data-primer.md) | [▶ 1.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-01-big-data-primer/lecture-01-01-course-introduction-slides.html) · [▶ 1.2](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-01-big-data-primer/lecture-01-02-big-data-primer-slides.html) |
| 02 | **[OSBDET & Foundations](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-02-osbdet-and-foundations)** | Jupyter notebooks, installing and validating OSBDET v26r1 (VirtualBox or UTM), essential Linux commands (also inside Jupyter) and Git & GitHub: branches, pull requests and your course portfolio repo | [2.1 Environment](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-01-course-environment.md) · [2.2 Linux commands](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-02-linux-commands.md) · [2.3 Git & GitHub](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-03-git-github-essentials.md) · [Lab 2.1 notebook: Linux in Jupyter](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lab-02-01-linux-in-jupyter.ipynb) | [▶ 2.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-02-osbdet-and-foundations/lecture-02-01-course-environment-slides.html) · [▶ 2.2](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-02-osbdet-and-foundations/lecture-02-02-linux-commands-slides.html) · [▶ 2.3](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-02-osbdet-and-foundations/lecture-02-03-git-github-essentials-slides.html) |

### Block II: Data Ingestion
| # | Session | What you'll learn | Materials | Slides |
|:-:|---|---|---|---|
| 03 | **[Data Ingestion](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-03-data-ingestion)** | Data sources, ingestion challenges, the open-source/cloud/third-party ecosystem and choosing a tool for each scenario (incl. Python + Airflow and Databricks Lakeflow Jobs) | [3.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-03-data-ingestion/lecture-03-01-data-ingestion.md) | [▶ 3.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-03-data-ingestion/lecture-03-01-data-ingestion-slides.html) |
| 04 | **[Apache NiFi](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-04-apache-nifi)** | NiFi's core components (FlowFile, Processor, Connection, Flow Controller, Process Group), standalone vs cluster architecture, what's new in NiFi 2 and when to choose Python + Airflow instead | [4.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-04-apache-nifi/lecture-04-01-apache-nifi.md) | [▶ 4.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-04-apache-nifi/lecture-04-01-apache-nifi-slides.html) |
| 05 | **[🧪 Lab: Data Ingestion](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-05-data-ingestion-lab)** | Exploring TfL's Unified API (browser, curl + jq, Python) and ingesting bike point data with NiFi: InvokeHTTP, data provenance, and exporting and re-importing flow definitions | [Lab 5.1 guide](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-05-data-ingestion-lab/lab-05-01-tfl-nifi-data-ingestion.md) | [▶ Lab 5.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-05-data-ingestion-lab/lab-05-01-tfl-nifi-data-ingestion-slides.html) |

### Block III: Data Storage
| # | Session | What you'll learn | Materials | Slides |
|:-:|---|---|---|---|
| 06 | **[Data Storage](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-06-data-storage)** | The storage layer, batch vs streaming storage, data locality and the cloud shift, hands-on HDFS, MinIO (S3 API) and Kafka in OSBDET; data classification, encodings and magic numbers, row vs columnar formats (Parquet, ORC, Avro) | [6.1 Data storage](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-06-data-storage/lecture-06-01-data-storage.md) · [6.2 Data & files fundamentals](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-06-data-storage/lecture-06-02-data-files-fundamentals.md) | [▶ 6.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-06-data-storage/lecture-06-01-data-storage-slides.html) · [▶ 6.2](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-06-data-storage/lecture-06-02-data-files-fundamentals-slides.html) |
| 07 | **[Batch & Streaming Storage](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-07-data-storage-batch-streaming)** | Data lakes: stages, design and zones, from data lake to lakehouse; Apache Kafka 4: messages, topics, partitions, producers, consumers and brokers, with live TfL events produced from Python | [7.1 Batch storage](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-07-data-storage-batch-streaming/lecture-07-01-batch-data-storage.md) · [7.2 Apache Kafka](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-07-data-storage-batch-streaming/lecture-07-02-apache-kafka.md) | [▶ 7.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-07-data-storage-batch-streaming/lecture-07-01-batch-data-storage-slides.html) · [▶ 7.2](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-07-data-storage-batch-streaming/lecture-07-02-apache-kafka-slides.html) |
| 08 | **[🧪 Lab: Data Storage](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-08-data-storage-lab)** | MovieLens batch ingestion from a landing zone into the HDFS raw zone (ListFile, FetchFile, UpdateAttribute, PutHDFS), and Binance dual ingestion from WebSocket streams into MinIO (batch) and Kafka (streaming) with NiFi | [Lab 8.1 MovieLens](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/lab-08-01-movielens-batch-ingestion.md) · [MovieLens flow](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/Batch_Data_Ingestion.json) · [MovieLens data](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/movielens-resources.zip) · [Lab 8.2 Binance](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/lab-08-02-binance-dual-ingestion.md) · [Binance flow](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/Binance_Dual_Ingestion.json) | [▶ Lab 8.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-08-data-storage-lab/lab-08-01-movielens-batch-ingestion-slides.html) · [▶ Lab 8.2](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-08-data-storage-lab/lab-08-02-binance-dual-ingestion-slides.html) |

### Block IV: Data Processing
| # | Session | What you'll learn | Materials | Slides |
|:-:|---|---|---|---|
| 09 | **[Data Processing](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-09-data-processing)** | Batch, stream and unified processing, ETL, SQL, graph and ML processing, workflow managers and the cloud | [9.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-09-data-processing/lecture-09-01-data-processing.md) | [▶ 9.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-09-data-processing/lecture-09-01-data-processing-slides.html) |
| 10 | **[Apache Hadoop](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-10-apache-hadoop)** | The original stack: HDFS, YARN and MapReduce, plus an optional MapReduce lab on MovieLens with Hadoop Streaming and Python | [10.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/lecture-10-01-apache-hadoop.md) · [Optional lab 10.1](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/lab-10-01-movielens-mapreduce.md) · [Genres mapper](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/genres-mapper.py) · [Genres reducer](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/genres-reducer.py) · [Rating mapper](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/movie-rating-mapper.py) · [Rating reducer](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/movie-rating-reducer.py) · [MovieLens data](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/movielens-resources.zip) | [▶ 10.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-10-apache-hadoop/lecture-10-01-apache-hadoop-slides.html) · [▶ Lab 10.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-10-apache-hadoop/lab-10-01-movielens-mapreduce-slides.html) |
| 11 | **[Apache Spark](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-11-apache-spark)** | Hadoop vs Spark, Spark's architecture (driver, executors, SparkSession), Spark 3.5 in OSBDET with Spark 4 notes, and an optional MovieLens lab in PySpark on Databricks Free Edition | [11.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-11-apache-spark/lecture-11-01-apache-spark.md) · [Optional lab 11.1](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-11-apache-spark/lab-11-01-movielens-pyspark-databricks.md) · [Lab notebook](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-11-apache-spark/lab-11-01-movielens-pyspark-databricks.ipynb) | [▶ 11.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-11-apache-spark/lecture-11-01-apache-spark-slides.html) · [▶ Lab 11.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-11-apache-spark/lab-11-01-movielens-pyspark-databricks-slides.html) |
| 12 | **[Apache Spark Data API](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-12-apache-spark-data-api)** | Spark's APIs and SparkSession, lazy evaluation, transformations vs actions and caching; the low-level RDD API (accumulators, broadcast variables) and the high-level DataFrame API with explicit schemas | [12.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-12-apache-spark-data-api/lecture-12-01-spark-data-api.md) | [▶ 12.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-12-apache-spark-data-api/lecture-12-01-spark-data-api-slides.html) |
| 13 | **Apache Spark Data Sources API** | *Coming soon* | — | — |
| 14 | **[Spark DataFrames, the Basics](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-14-apache-spark-dataframes-basics)** | DataFrames API I: creating, inspecting and transforming DataFrames (select, filter, rename, sort) on MovieLens, with a cheat sheet | [14.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-14-apache-spark-dataframes-basics/lecture-14-01-spark-dataframes-basics.md) | [▶ 14.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-14-apache-spark-dataframes-basics/lecture-14-01-spark-dataframes-basics-slides.html) |
| 15 | **[Spark DataFrames in Detail](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-15-apache-spark-dataframes-in-detail)** | DataFrames API II: column functions (math, strings, arrays, dates and timestamps) and aggregations | [15.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-15-apache-spark-dataframes-in-detail/lecture-15-01-spark-dataframes-in-detail.md) | [▶ 15.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-15-apache-spark-dataframes-in-detail/lecture-15-01-spark-dataframes-in-detail-slides.html) |
| 16 | **[🧪 Lab: Spark DataFrames](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-16-apache-spark-dataframes-lab)** | TfL bike point analysis with the DataFrames API on MinIO data; loading Madrid's air quality data into HDFS and processing it with a Spark job | [Lab 16.1 TfL](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-16-apache-spark-dataframes-lab/lab-16-01-tfl-bike-point-spark-dataframes.md) · [Lab 16.1 notebook](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-16-apache-spark-dataframes-lab/lab-16-01-tfl-bike-point-spark-dataframes.ipynb) · [TfL flow](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-16-apache-spark-dataframes-lab/TfL_Bike_Points_info_to_MinIO_%28S3%29.json) · [Lab 16.2 Air quality into HDFS](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-16-apache-spark-dataframes-lab/lab-16-02-madrid-air-quality-into-hdfs.md) · [Air quality data](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-16-apache-spark-dataframes-lab/airqualitydata.zip) · [Lab 16.3 Air quality analysis](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-16-apache-spark-dataframes-lab/lab-16-03-madrid-air-quality-spark-analysis.md) · [Lab 16.3 notebook](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-16-apache-spark-dataframes-lab/lab-16-03-madrid-air-quality-spark-analysis.ipynb) | [▶ Lab 16.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-16-apache-spark-dataframes-lab/lab-16-01-tfl-bike-point-spark-dataframes-slides.html) · [▶ Lab 16.2](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-16-apache-spark-dataframes-lab/lab-16-02-madrid-air-quality-into-hdfs-slides.html) · [▶ Lab 16.3](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-16-apache-spark-dataframes-lab/lab-16-03-madrid-air-quality-spark-analysis-slides.html) |
| 17 | **[🧪 Lab: Exploratory Data Analysis](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-17-apache-spark-exploratory-data-analysis-lab)** | Flights EDA with Spark: metadata, data profiling (statistics, nulls, cardinality, frequent values) and business questions on delays | [Lab 17.1 guide](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-17-apache-spark-exploratory-data-analysis-lab/lab-17-01-flights-eda-spark.md) · [Lab notebook](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-17-apache-spark-exploratory-data-analysis-lab/lab-17-01-flights-eda-spark.ipynb) · [Flights data](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-17-apache-spark-exploratory-data-analysis-lab/flights_jan08.csv) | [▶ Lab 17.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-17-apache-spark-exploratory-data-analysis-lab/lab-17-01-flights-eda-spark-slides.html) |
| 18 | **[🧪 Lab: Spark SQL API](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-18-apache-spark-sql-api-lab)** | TfL bike point analysis with temporary views and SQL queries, plus SQL challenges | [Lab 18.1 guide](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-18-apache-spark-sql-api-lab/lab-18-01-tfl-bike-point-spark-analysis.md) · [Lab notebook](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-18-apache-spark-sql-api-lab/lab-18-01-tfl-bike-point-spark-analysis.ipynb) · [TfL flow](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-18-apache-spark-sql-api-lab/TfL_Bike_Points_info_to_MinIO_%28S3%29.json) | [▶ Lab 18.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-18-apache-spark-sql-api-lab/lab-18-01-tfl-bike-point-spark-analysis-slides.html) |

### Wrap-up
| # | Session | What you'll learn | Materials | Slides |
|:-:|---|---|---|---|
| 19 | **[Course Outline](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-19-course-outline)** | The journey so far: foundations, ingestion, storage and processing, what you built, the objectives checklist and what's next | [19.1 Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-19-course-outline/lecture-19-01-course-outline.md) | [▶ 19.1](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-19-course-outline/lecture-19-01-course-outline-slides.html) |
| 20 | **Presentations & Final Exam** | Group assignment presentations and the final exam | — | — |

## Group Assignment
**[From Raw Data to Insights](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-00-group-assignment/group-assignment.md)**: design and run an end-to-end big data pipeline (ingestion, storage and processing) on a relevant use case, and present the insights you found. · [▶ Slides](https://raw.githack.com/ie-tech-university/modern-data-architectures-i/main/session-00-group-assignment/group-assignment-slides.html)

## Assessment
| Component | Weight |
|---|---|
| Class participation and knowledge checks | 10% |
| Hands-on laboratories | 10% |
| Intermediate test | 20% |
| Final exam | 30% |
| Group assignment: deliverables and presentation | 15% |
| Group assignment: individual technical walkthrough | 15% |

> Attendance is **mandatory**: more than 20% absences means a 0 in class participation, and more than 30% means failing the course.
