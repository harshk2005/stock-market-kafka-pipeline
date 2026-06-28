# Stock Market Real-Time Data Pipeline

## Architecture

This project builds an end-to-end data pipeline using:
- **Producer:** Python script to fetch real-time market data.
- **Broker:** Apache Kafka running on AWS EC2.
- **Consumer:** PySpark to process and store data into AWS S3.

## Technologies
- Python, PySpark, Apache Kafka, AWS (EC2, S3), Git.

## How to Run
1. Start your Kafka broker on the AWS EC2 instance.
2. Run the producer script to begin streaming data.
3. Run the consumer script to process the live stream.
