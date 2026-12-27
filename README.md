# elk-monitoring

# ELK Stack Log Monitoring

A Docker Compose-based centralized logging system using Elasticsearch, Logstash, Filebeat, and Kibana.

## Architecture

Application Logs
      |
      v
   Filebeat
      |
      v
   Logstash (5044)
      |
      v
 Elasticsearch (9200)
      |
      v
    Kibana (5601)

## Technology Stack

- Elasticsearch 8.17.3 – Stores and indexes logs.
- Logstash 8.17.3 – Parses, transforms, and processes log events.
- Filebeat 8.17.3 – Collects and forwards application logs.
- Kibana 8.17.3 – Searches and visualizes log data.
- Docker Compose – Runs the complete stack.

## Project Features

- Centralized application log collection.
- Log parsing using Grok patterns.
- Extraction of timestamp, log level, transaction ID, and service.
- Timestamp normalization using Asia/Kolkata timezone.
- Daily Elasticsearch indices.
- Kibana data view and dashboards.
- Persistent Docker volumes.
- Resource limits for containers.

## Prerequisites

- Docker Desktop
- Docker Compose
- Git

## Start the Project

Clone the repository:

```bash
git clone https://github.com/ayushbishtcode/elk-monitoring.git
cd elk-monitoring
