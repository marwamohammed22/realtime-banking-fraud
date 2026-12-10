# Real-Time Fraud Detection Pipeline

An end-to-end streaming pipeline that simulates bank transactions, detects suspicious ones in real time, and visualizes the results in a dashboard. Built entirely on free cloud tiers.

>  All data is simulated. This is a learning project, not a production system.

## Architecture
<img width="2000" height="760" alt="architecture" src="https://github.com/user-attachments/assets/6096c3e4-d0ee-47e7-bd67-7d828ea4411c" />

Python Producer → Apache Kafka (Aiven) → PySpark Structured Streaming → PostgreSQL (Neon) → Looker Studio
![Uploading architecture.png…]()


## Tech Stack
- **Python**: transaction simulator
- **Apache Kafka (Aiven)**: real-time message streaming
- **PySpark Structured Streaming**: processing and fraud flagging
- **PostgreSQL (Neon)**: storage
- **Looker Studio**: interactive dashboard
- **Google Colab**: runtime environment

## Fraud Rules
A transaction is flagged if:
1. Amount > 7,000
2. Country is RU or NG and amount > 3,000
3. Merchant is Crypto-Exchange and amount > 2,000

Each flagged transaction gets a `fraud_reason`.

## Dashboard
<img width="1058" height="883" alt="image" src="https://github.com/user-attachments/assets/b6a1f75d-d259-4768-b413-df684b5299e7" />


Live dashboard: [LOOKER_STUDIO_LINK](https://datastudio.google.com/s/muzIGfQMCUU)]

Shows total transactions, total amount, fraud cases, fraud rate, activity over time, fraud by country/merchant, fraud reasons, and the latest suspicious transactions.

## How to Run
1. Create a Kafka service on Aiven and a topic named `transactions`.
2. Create a PostgreSQL project on Neon and run `sql/create_table.sql`.
3. Upload the Kafka certificates (`ca.pem`, `service.cert`, `service.key`) to Colab.
4. Run `notebooks/02_spark_streaming.ipynb` first (it waits for data).
5. Run `notebooks/01_producer.ipynb` to start sending transactions.
6. Connect Looker Studio to Neon and build the dashboard.

Replace the placeholders (`YOUR_HOST`, `YOUR_NEON_PASSWORD`, ...) with your own credentials. Never commit credentials or certificates.

## Lessons Learned
- Kafka authentication: SASL connections kept resetting, and switching to client-certificate authentication solved it.
- Spark needs Java keystore/truststore files, so the PEM certificates must be converted first.
- Keep secrets out of notebooks before pushing to GitHub.
- Streaming means the Spark job must keep running to move data from Kafka to the database.

## Possible Improvements
- Detect multiple transactions from the same account within a minute (windowed aggregations)
- Add an anomaly detection model (e.g., Isolation Forest) for risk scoring
- Add an accounts dimension table (star schema)
