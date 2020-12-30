# Configuration guide for FossDash

FossDash is a Grafana based dashboard for you FOSSology usage and system metrics.

It is two-fold:
1. FOSSology regularly exports usage and system metrics to an external database
2. A pre-configured InfluxDB + Grafana solution collects, stores and displays graphs

Moreover, you may also:
- export FOSSology metrics to any other InfluxDB compatible service
- integrate multiple FOSSology instances, and/or combine any other kind of data from other services

