Fossdash configuration can be done on this page.

![image](https://github.com/fossology/fossology/assets/9692764/b40796a3-e353-4f96-93f0-8ea900a43d56)

| Setting | Use |
| --- | --- |
| Enable/Disable Fossdash | Start or stop sending metrics. |
| FossDash Endpoint URL | The InfluxDB write URL, for example `http://localhost:8086/write?db=fossology_db`. Empty: off. |
| Fossdash metric-reporting config | Which metrics to send. Empty: the default set. |
| cron job to run script | When the publishing script runs (cron syntax). |
| Fossology instance name | Name of this server in the dashboards. Empty: a generated UUID. |
| Fossdash reported files cleaning | Days to keep metrics that were sent. Empty: no cleanup. |
| Auth_type for InfluxDB | Token based, or user name and password. |
| InfluxDB user, password, encoded token | The credentials for that method. |

See [[FossDash:-Deploy-and-Configure]] for setting up the FossDash server.
