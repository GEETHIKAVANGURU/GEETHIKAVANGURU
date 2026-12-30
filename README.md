## Geethika Vanguru · Analytics & Data Engineering

I build data pipelines that make it possible to trace a reported number back to its source. I’m completing an MS in Information Technology at Worcester Polytechnic Institute in May 2027 and seeking **Analytics Engineer** and **Junior Data Engineer** roles.

### [DockPulse](https://github.com/GEETHIKAVANGURU/dockpulse) · Apache Airflow, PySpark, Amazon S3, Parquet

How do you recover from an interrupted upload without counting a shipment twice? I built a daily pipeline that publishes a batch only after its files pass checksum verification. A local run reconciled **116,000 synthetic rows** into **100,000 shipments**, 15,000 duplicate or superseded records and 1,000 rejects. I tested the full Airflow workflow with emulated S3.

[Airflow DAG](https://github.com/GEETHIKAVANGURU/dockpulse/blob/main/dags/dispatch.py) · [Spark transformations](https://github.com/GEETHIKAVANGURU/dockpulse/blob/main/transform.py) · [Failure and retry tests](https://github.com/GEETHIKAVANGURU/dockpulse/blob/main/tests/test_pipeline.py)

### [RevenueFlow](https://github.com/GEETHIKAVANGURU/revenueflow) · Python, PostgreSQL, dbt, Streamlit

**What happens to revenue when two source files overlap?** I modeled **1,067,371 retail transaction lines** across **604 reporting days**. The pipeline flagged 22,523 possible duplicate copies. I measured how excluding those rows changed reported sales and cancellations, and documented where the rule could be wrong.

[Inspect the daily revenue SQL](https://github.com/GEETHIKAVANGURU/revenueflow/blob/main/dbt/models/marts/mart_daily_revenue.sql) · [Browse the tests](https://github.com/GEETHIKAVANGURU/revenueflow/tree/main/tests) · [Review the CI workflow](https://github.com/GEETHIKAVANGURU/revenueflow/blob/main/.github/workflows/ci.yml)

### [Relay](https://github.com/GEETHIKAVANGURU/revenueflow/tree/main/relay) · Python, SQLite, automated testing

An analyst can inspect a query, approve it once and check the result against a cited target. The offline demo uses synthetic data. Its [eight tests](https://github.com/GEETHIKAVANGURU/revenueflow/blob/main/relay/test_relay.py) cover cases such as expired approvals and the difference between zero revenue and missing records.

### [Amazon PC review analysis](https://github.com/GEETHIKAVANGURU/amazon-review-nlp-analysis) · pandas, scikit-learn

I used keyword counts and topic modeling to identify recurring complaints about screens, storage and batteries. Review mentions describe customer experiences. Estimating hardware failure rates would also require sales and repair records.

[Connect on LinkedIn](https://www.linkedin.com/in/geethika-vanguru-989669274/)
