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
2. Install the course environment, **OSBDET 2026**, following the [Course Environment guide](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-01-big-data-primer/lecture-1-3-course-environment.md):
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
| 01 | **[Big Data Primer](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-01-big-data-primer)** | The 4 Vs, the origins of Hadoop, use cases, the Big Data ecosystem and the OSBDET course environment | [Introduction](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-01-big-data-primer/lecture-1-1-course-introduction.md) · [Primer](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-01-big-data-primer/lecture-1-2-big-data-primer.md) · [Environment](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-01-big-data-primer/lecture-1-3-course-environment.md) |

### Block II: Data Ingestion
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 02 | **[Data Ingestion](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-02-data-ingestion)** | Data sources, ingestion challenges and choosing a tool for each scenario | [Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-02-data-ingestion/lecture-2-1-data-ingestion.md) |
| 03 | **[Apache NiFi](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-03-apache-nifi)** | FlowFiles, processors, NiFi architecture and alternatives such as Airflow | [Notes](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-03-apache-nifi/lecture-3-1-apache-nifi.md) |
| 04 | **[Lab: Data Ingestion](https://github.com/ie-tech-university/modern-data-architectures-i/tree/main/session-04-data-ingestion-lab)** | Ingesting Transport for London bike point data with Apache NiFi: InvokeHTTP, data provenance and exporting flow definitions | [Lab guide](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-04-data-ingestion-lab/lab-4-1-tfl-nifi-data-ingestion.md) · [Flow definition](https://github.com/ie-tech-university/modern-data-architectures-i/blob/main/session-04-data-ingestion-lab/TfL_Bike_Points_info_to_MinIO_%28S3%29.json) |

### Block III: Data Storage
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 05 | Data Storage | Storage needs in Big Data projects and options depending on requirements | — |
| 06 | Batch & Streaming Storage | HDFS, S3, data lakes and Apache Kafka | — |
| 07 | Lab: Data Storage | Working with distributed storage in the course environment | — |

### Block IV: Data Processing
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 08 | Data Processing | Batch and streaming processing for different use cases | — |
| 09 | Apache Hadoop | The original stack: YARN, HDFS and MapReduce | — |
| 10 | Apache Spark | What Spark is and its typical use cases | — |

### Block V: Spark APIs & Analytics
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 11 | Spark Data APIs | The low-level API (RDDs) and the Structured API | — |
| 12 | Spark Data Sources API | Core and community data sources, DataFrames and MongoDB | — |
| 13 | DataFrames API I | Schemas, rows, columns, expressions, conditions and types | — |
| 14 | DataFrames API II | Aggregations, joins and UDFs | — |
| 15 | Lab: DataFrames API | Transforming data with the DataFrame API | — |
| 16 | Reference Exploratory Data Analysis | Exploratory analysis of US flights with Spark | — |
| 17 | Spark SQL API | Querying distributed data with Spark SQL | — |
| 18 | Lab: Spark SQL | Solving analytical questions with Spark SQL | — |

### Block VI: Review & Final Exam
| # | Session | What you'll learn | Materials |
|:-:|---|---|---|
| 19 | Course Review | A recap of the whole Big Data lifecycle | — |
| 20 | Final Exam | Cumulative multiple-choice test | — |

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
