# Retail Sales Analysis using PySpark

## Project Overview
This project demonstrates retail sales analysis using PySpark and Spark SQL on the BigMart dataset.

The project covers:
- Data ingestion
- Data cleaning
- Null handling
- Feature engineering
- Aggregations
- Window functions
- Spark SQL analysis
- Performance optimization
- Parquet handling

---

## Technologies Used
- PySpark
- Spark SQL
- Databricks
- Python
- Parquet

---

## Project Structure

```text
pyspark-retail-sales-analysis/
│
├── data/
├── notebooks/
├── scripts/
├── screenshots/
├── output/
```

---

## Key Learnings
- DataFrame transformations
- withColumn()
- when/otherwise
- groupBy aggregations
- Window functions
- Spark execution concepts
- CSV and Parquet operations

---

## Sample SQL Query

```sql
SELECT Outlet_Type,
       AVG(Item_MRP) avg_price
FROM bigmart
GROUP BY Outlet_Type
ORDER BY avg_price DESC;
```

---

## Author
Vaibhav Pandey