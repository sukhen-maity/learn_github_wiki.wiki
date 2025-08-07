
## Objective
Shield is a generic framework that enables any user/application to detect & report anomalies dynamically. Shield also provides sophisticated UI to view, filter and analyze anomalies using dashboard.

Consumers will be able to use and interact with Shield by invoking REST API endpoints. All the SQL generation, job scheduling, execution and anomaly reporting will be managed by Shield, leaving user having to interact with simple REST API endpoint abstraction layer.

## Features
Shield is consists of 2 main components: Backend and Dashboard 

##### Shield Backend
Shield backend is built on top of GCP platform using various technologies like Airflow, BigQuery etc. The detail component design of Shield Backend is explained below. It will have the following API exposed for user to interact with:
* /register/app: This will enable a user to register itself to Shield. The request will also contain a JSON schema of anomaly data, user want to see in the dashboard. This will return a newly generated <app_ID> registered.
* /<app_ID>/template: This POST method will create new template. The request body will contain a template file. Shield will return newly generated <template_ID>.
* /<app_ID>/<template_ID>/schedule: This will generate SQLs from template, based on the given parameter map and schedule BigQuery job using Airflow. The request body will contain parameter map, cron schedule expression, which will be used to generate SQL from template and schedule using cron expression. This will return a <job_ID>

The job will run at scheduled interval and insert generated anomalies into with Anomaly history table.

There will also be other API to update/delete resources mentioned above.

##### Shield Dashboard
Shield Dashboard will show all the anomalies in user-friendly graphical interface. The dashboard will show anomalies generated and closed over time series graph. [Other main features to be filled]
This component will also define APIs for programmable interaction:

* /<app_ID>/anomaly: This API is used to read/search all anomalies fulfilling the criteria. Criteria are received in request body.
* /<app_ID>/<anomaly_ID>/status: This API is used to update the status of any anomaly.



