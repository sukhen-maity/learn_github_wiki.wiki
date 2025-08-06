
## Objective
Shield is a generic framework that enables any user/application to detect & report anomalies dynamically. Shield also provides sophisticated UI to view, filter and analyze anomalies using dashboard.

Consumers will be able to use and interact with Shield by invoking REST API endpoints. All the SQL generation, job scheduling, execution and anomaly reporting will be managed by Shield, leaving user having to interact with simple REST API endpoint abstraction layer.

## Features
Shield is divided into 2 main components: Backend and Dashboard 

##### Shield Backend
Shield backend is built on top of GCP platform using various technologies like Airflow, BigQuery etc. The detail component design of Shield Backend is explained below. It will have the following API exposed for user to interact with:
* /register/user: This will enable a user to register itself to Shield. The request will also contain a JSON schema of anomaly data, user want to see in the dashboard. This will return a newly generated <user_ID> registered.
* /<user_ID>/template: This POST method will create new template. The request body will contain a template file. Shield will return newly generated <template_ID>.
* /<user_ID>/<template_ID>/schedule: This will create SQLs from template and schedule BigQuery job using Airflow. The request body will contain parameter map, cron schedule expression, which will be used to generate SQL from template and schedule using cron expression.

The job will run in scheduled interval and populate anomaly table with anomalies generated.

##### Shield Dashboard



