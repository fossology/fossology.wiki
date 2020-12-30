# Configuration guide for FossDash

FossDash is a Grafana based dashboard for you FOSSology usage and system metrics.

It is two-fold:
1. FOSSology: regularly exports usage and system metrics to an external database
2. FossDash: A pre-configured InfluxDB + Grafana solution collects, stores and displays graphs

Moreover, you may also:
- export FOSSology metrics to any other InfluxDB compatible service
- integrate multiple FOSSology instances, and/or combine any other kind of data from other services

This guide will walk you through Docker deployment and configuration of the FossDash service:
1. Deploy FOSSology
1. Configure and deploy FossDash
1. Configure FossDash on FOSSology

## Deploy FOSSology
**The minimum version of FOSSology is 3.10** *<- UPDATE*

Deploy Fossology as usual, and make sure the `Admin->Fossdash` menu entry is available

![Admin->Fossdash menu entry](/home/dqxn4211/Pictures/Selection_650.png)