## Geethika Vanguru · Analytics & Data Engineering

I build data pipelines that make it possible to trace a reported number back to its source. I’m completing an MS in Information Technology at Worcester Polytechnic Institute in May 2027 and seeking **Analytics Engineer** and **Junior Data Engineer** roles.

### [RevenueFlow](https://github.com/GEETHIKAVANGURU/revenueflow) · Python, PostgreSQL, dbt, Streamlit

**What happens to revenue when two source files overlap?** I modeled **1,067,371 retail transaction lines** across **604 reporting days**. The pipeline flagged 22,523 possible duplicate copies. I measured how excluding those rows changed reported sales and cancellations, and documented where the rule could be wrong.

[Inspect the daily revenue SQL](https://github.com/GEETHIKAVANGURU/revenueflow/blob/main/dbt/models/marts/mart_daily_revenue.sql) · [Browse the tests](https://github.com/GEETHIKAVANGURU/revenueflow/tree/main/tests) · [Review the CI workflow](https://github.com/GEETHIKAVANGURU/revenueflow/blob/main/.github/workflows/ci.yml)

### [Relay](https://github.com/GEETHIKAVANGURU/revenueflow/tree/main/relay) · Python, SQLite, automated testing

An analyst can inspect a query, approve it once and check the result against a cited target. The offline demo uses synthetic data. Its [eight tests](https://github.com/GEETHIKAVANGURU/revenueflow/blob/main/relay/test_relay.py) cover cases such as expired approvals and the difference between zero revenue and missing records.

### [Amazon PC review analysis](https://github.com/GEETHIKAVANGURU/amazon-review-nlp-analysis) · pandas, scikit-learn

I used keyword counts and topic modeling to identify recurring complaints about screens, storage and batteries. Review mentions describe customer experiences. Estimating hardware failure rates would also require sales and repair records.

[Connect on LinkedIn](https://www.linkedin.com/in/geethika-vanguru-989669274/)
