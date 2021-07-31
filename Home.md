Welcome to the Yelp_Review_Alert wiki!


Conception
Purpose:
Build a Real time spam alert system for Yelp reviews to report users posting high volume of comments in defined period of time (Alert 1), business getting high volume comments in defined period of time (Alert 2). In Addition a Machine Learning language model which in near real time moderates and alerts abusive language (Alert 3) in a reviews free text. 
Process:
(1) Simulate a stream of data with python using Json file.
(2) Produced into Kafka.
(3) Consumed with the Spark , and perform continuous time window aggregations.
(4) Alert if thresholds breached 
(5) Store history in MySQL database for reporting.
(6) ML model will take in text and score with Language model. When high probability of offensive , alert 3 is sent immediately.
(7) All incoming raw data is stored in a data lake stored in Parquet files.
Architecture Choice:
Spark and Kafka are high tech scalable tools for real time processing. MySql database is best for reporting trends and user analysis. Data lake optimised storage with all information streaming for safe keeping and further aggregations if needed. Kappa Architecture allowing a singular near real time system. Downside is that ML calculation may slow the process.


