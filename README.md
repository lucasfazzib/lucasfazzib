### Lucas Fazzi

Senior Data Engineer. I build lakehouses on **Azure** and **Databricks** that feed analytics and AI.

```sql
MERGE INTO lucas
USING today
   ON lucas.topic = today.topic
 WHEN MATCHED     THEN UPDATE SET *   -- get better at it
 WHEN NOT MATCHED THEN INSERT *       -- learn it
-- no DELETE: mistakes are history too
```

**Things I've built**

- [data-engineering-lab](https://github.com/lucasfazzib/data-engineering-lab): the open-source data stack, one small Docker lab at a time
- [salesforce-realtime-lakehouse](https://github.com/lucasfazzib/salesforce-realtime-lakehouse): Salesforce CDC into Delta Lake, near real time and replayable
- [forge-api](https://github.com/lucasfazzib/forge-api): a self-hosted AI lab with local models and typed tools
- [osrs-flipping-advisor](https://github.com/lucasfazzib/osrs-flipping-advisor): a market-data pipeline for a game economy

**Daily** &nbsp; Python, SQL, PySpark, Delta Lake, Unity Catalog<br>
**Learning in public** &nbsp; dbt, DuckDB, Kafka, Debezium, Flink

[LinkedIn](https://www.linkedin.com/in/lucas-fazzi/) · [Email](mailto:lucasfazzi@hotmail.com)
