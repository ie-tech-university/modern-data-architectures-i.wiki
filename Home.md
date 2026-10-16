# Modern Data Architectures for Big Data I

Welcome to the **Master in Management (MIM)** Modern Data Architectures for Big Data I course at IE University.

This Wiki serves as your primary textbook and concepts guide. Here you will find the theoretical foundations for every session, the course environment setup, and the guidelines for our labs.

## Professor
**Gustavo Martin Vela**  
AI Engineer at IBERDROLA  
[gustavom@faculty.ie.edu](mailto:gustavom@faculty.ie.edu)

## Learning Objectives
* Explain how modern Big Data architectures support scalable, data-driven organizations.
* Compare ingestion, storage and processing approaches by scalability, latency and reliability.
* Describe the core components and principles behind Apache NiFi, Apache Kafka and Apache Spark.
* Design simple end-to-end Big Data pipelines integrating ingestion, storage and distributed processing.
* Transform and analyze large datasets with Spark DataFrames and Spark SQL.

## Getting Started
1. Check that your laptop meets the **minimum requirements**: 16 GB RAM and at least 50 GB of free disk.
2. Install the course environment, **OSBDET 2026**, following the [Course Environment guide](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-01-course-environment.md):
   * Windows and Intel Macs: **VirtualBox** journey.
   * Apple Silicon Macs (M1–M4): **UTM** journey.
3. Open OSBDET's WebUI at `http://localhost:2026` and use **OSBDET's Jupyter** at `http://localhost:28888/lab`, not your local one.
4. Clone the main repository to access the session materials:
   `git clone https://github.com/ie-tech-university/modern-data-architectures-i.git`

## Course Architecture
```mermaid
graph TD
    B1[Block I: Big Data Foundations] --> B2[Block II: Data Ingestion]
    B2 --> B3[Block III: Data Storage]
    B3 --> B4[Block IV: Data Processing]
    B4 --> B5[Block V: Spark APIs & Analytics]
    B5 --> B6[Block VI: Review & Final Exam]

    style B1 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B2 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B3 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B4 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B5 fill:#f9f9f9,stroke:#333,stroke-width:2px
    style B6 fill:#f9f9f9,stroke:#333,stroke-width:2px
```

## Course Roadmap

Session links are added as each session's materials are published. 🧪 marks a hands-on lab.

### Block I: Big Data Foundations
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 01 | **[Big Data Primer](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-01-big-data-primer)** | Course introduction, the 4 Vs, the origins of Hadoop, use cases, the Big Data ecosystem and Big Data today (lakehouses, streaming, cloud and AI) | [Introduction](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-01-big-data-primer/lecture-01-01-course-introduction.md) · [Primer](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-01-big-data-primer/lecture-01-02-big-data-primer.md) |
| 02 | **[OSBDET & Foundations](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-02-osbdet-and-foundations)** | Jupyter notebooks, installing and validating the OSBDET course environment, essential Linux commands and Git & GitHub for collaboration | [Environment](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-01-course-environment.md) · [Linux commands](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-02-linux-commands.md) · [Linux practice notebook](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/linux-in-jupyter-practice.ipynb) · [Git & GitHub](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-osbdet-and-foundations/lecture-02-03-git-github-essentials.md) |

### Block II: Data Ingestion
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 03 | **[Data Ingestion](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-03-data-ingestion)** | Data sources, ingestion challenges, the open-source/cloud/third-party ecosystem and choosing a tool for each scenario (incl. Python + Airflow and Databricks Lakeflow Jobs) | [Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-03-data-ingestion/lecture-03-01-data-ingestion.md) |
| 04 | **[Apache NiFi](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-04-apache-nifi)** | FlowFiles, processors, NiFi 2 architecture and alternatives such as Airflow | [Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-04-apache-nifi/lecture-04-01-apache-nifi.md) |
| 05 🧪 | **[Lab: Data Ingestion](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-05-data-ingestion-lab)** | Ingesting Transport for London bike point data with Apache NiFi: InvokeHTTP, data provenance and exporting flow definitions | [Lab guide](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-05-data-ingestion-lab/lab-05-01-tfl-nifi-data-ingestion.md) · [Flow definition](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-05-data-ingestion-lab/TfL_Bike_Points_info_to_MinIO_%28S3%29.json) |

### Block III: Data Storage
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 06 | **[Data Storage](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-06-data-storage)** | The storage layer, batch vs streaming storage, HDFS, MinIO and Kafka in OSBDET; data classification and file formats (Parquet, ORC, Avro) | [Data storage](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-06-data-storage/lecture-06-01-data-storage.md) · [Data & files fundamentals](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-06-data-storage/lecture-06-02-data-files-fundamentals.md) |
| 07 | **[Batch & Streaming Storage](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-07-data-storage-batch-streaming)** | Data lakes, zones and design, from data lake to lakehouse, and Apache Kafka 4: topics, partitions, producers, consumers and brokers | [Batch storage](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-07-data-storage-batch-streaming/lecture-07-01-batch-data-storage.md) · [Apache Kafka](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-07-data-storage-batch-streaming/lecture-07-02-apache-kafka.md) |
| 08 🧪 | **[Lab: Data Storage](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-08-data-storage-lab)** | MovieLens batch ingestion into an HDFS data lake, and Binance dual (batch + streaming) ingestion into MinIO and Kafka with NiFi | [MovieLens lab](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/lab-08-01-movielens-batch-ingestion.md) · [MovieLens flow](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/Batch_Data_Ingestion.json) · [Binance lab](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/lab-08-02-binance-dual-ingestion.md) · [Binance flow](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-08-data-storage-lab/Binance_Dual_Ingestion.json) |

### Block IV: Data Processing
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 09 | **[Data Processing](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-09-data-processing)** | Batch, stream and unified processing, ETL, SQL, graph and ML processing, workflow managers and the cloud | [Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-09-data-processing/lecture-09-01-data-processing.md) |
| 10 | **[Apache Hadoop](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-10-apache-hadoop)** | The original stack: HDFS, YARN and MapReduce, plus an optional MapReduce lab on MovieLens with Hadoop Streaming and Python | [Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/lecture-10-01-apache-hadoop.md) · [🧪 Optional lab](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/lab-10-01-movielens-mapreduce.md) · [Genres mapper](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/genres-mapper.py) · [Genres reducer](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/genres-reducer.py) · [Rating mapper](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/movie-rating-mapper.py) · [Rating reducer](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-10-apache-hadoop/movie-rating-reducer.py) |
| 11 | **[Apache Spark](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-11-apache-spark)** | Hadoop vs Spark, Spark 4 architecture (driver, executors, SparkSession), Spark in OSBDET, and the MovieLens lab in PySpark on Databricks Free Edition | [Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-11-apache-spark/lecture-11-01-apache-spark.md) · [🧪 Databricks lab](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-11-apache-spark/lab-11-01-movielens-pyspark-databricks.md) · [Lab notebook](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-11-apache-spark/lab-11-01-movielens-pyspark-databricks.ipynb) |

### Block V: Spark APIs & Analytics
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 12 | Spark Data APIs | The low-level API (RDDs) and the Structured API | — |
| 13 | Spark Data Sources API | Core and community data sources, DataFrames and MongoDB | — |
| 14 | DataFrames API I | Schemas, rows, columns, expressions, conditions and types | — |
| 15 | DataFrames API II | Aggregations, joins and UDFs | — |
| 16 🧪 | Lab: DataFrames API | Transforming data with the DataFrame API | — |
| 17 | Reference Exploratory Data Analysis | Exploratory analysis of US flights with Spark | — |
| 18 | Spark SQL API | Querying distributed data with Spark SQL | — |
| 19 🧪 | Lab: Spark SQL | Solving analytical questions with Spark SQL | — |

### Block VI: Review & Final Exam
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 20 | Course Review | A recap of the whole Big Data lifecycle | — |
| 21 | Final Exam | Cumulative multiple-choice test | — |

## Assessment
| Component | Weight |
|---|---|
| Class participation and knowledge checks | 10% |
| Hands-on laboratories | 10% |
| Intermediate test | 20% |
| Final exam | 30% |
| Group assignment: deliverable and presentation | 15% |
| Group assignment: individual technical walkthrough | 15% |

> You need at least **5 out of 10** in both the intermediate test and the final exam to pass the course.
