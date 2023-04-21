# Monitoring
>* https://prometheus.io/
>* https://grafana.com/

| Info                                                                         | Status                                                                                                                                      |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Default Credentials for Grafana                                                              | - Username: [`admin`](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/monitoring/grafana/.env_grafana)<br/> - Password: [`changeme`](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/monitoring/secrets/grafana_admin_password.txt) |
| Traefik Reverse Proxy Location | - `/grafana` <br/> - `/prometheus`

***

* Docker swarm stack [services/monitoring](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/monitoring)

## Stack Info
Docker containers in this stack

* Prometheus
* Grafana
* cAdvisor
* Blackbox exporter
* Node exporter
* Speedtest exporter

## Configuration
* Traefik reverse proxy is configured with labels

| Config | Description |
| ------ | ----------- |
| [services/monitoring/grafana](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/monitoring/grafana) | Grafana related |
| [services/monitoring/prometheus](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/monitoring/prometheus) | Prometheus related |
| [services/monitoring/blackbox](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/monitoring/blackbox) | Blackbox related |

```
$ cd services/monitoring
$ tree .
.
├── blackbox
│   └── blackbox.yml
├── docker-stack.yml
├── grafana
│   └── provisioning
│       ├── dashboards
│       │   ├── blackbox.json
│       │   ├── dashboard.yml
│       │   ├── docker_containers.json
│       │   ├── docker_host.json
│       │   ├── internet-connection.json
│       │   ├── monitor_services.json
│       │   └── node-exporter-full.json
│       └── datasources
│           └── datasource.yml
├── prometheus
│   ├── alert.rules
│   ├── pinghosts.yml
│   └── prometheus.yml
└── secrets
    └── grafana_admin_password.txt

8 directories, 14 files
```

## References
* https://github.com/veerendra2/raspberrypi-homeserver/issues/34#issuecomment-1326854587
