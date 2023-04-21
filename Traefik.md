# Traefik Proxy
> https://traefik.io/traefik/

***

* Docker swarm stack [services/traefikv2](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/traefikv2)

## Stack Info
Docker containers in this stack
* Traefik

## Configuration

* [traefik.yml](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/traefikv2/traefik.yml) deploys a dummy stack which creates 2 networks that are directly attached to traefik container

  > https://docs.docker.com/engine/reference/commandline/network_create/#internal

  * `private_traefikv2` -> `internal: true`
  * `public_traefikv2` -> `internal: false`

* Traefik creates default certificates while it bootstraps. Custom certificates can placed in [services/traefikv2/config/ssl](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/traefikv2/config/ssl), add in [services/traefikv2/config/dynamic.toml](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/traefikv2/config/dynamic.toml) and [services/traefikv2/config/traefik.toml#L26](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/traefikv2/config/traefik.toml#L26)

```
cd services/traefikv2/
$ tree .
.
├── config
│   ├── dynamic.toml
│   ├── ssl
│   │   └── cert.conf
│   └── traefik.toml
├── docker-stack.yml
└── traefik.yml

3 directories, 5 files
```
