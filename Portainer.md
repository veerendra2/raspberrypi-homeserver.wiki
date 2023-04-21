# Portainer
> https://www.portainer.io/

| | |
| ---------------------------------------------------------------------------- | -------------------------- |
| Default credentials                                                              | - Username: `admin` <br/> - Password: [`changeme`](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/portainer/secrets/portainer_admin_password.txt) |
| Traefik reverse Proxy Location | `/portainer` |

***

* Docker swarm stack [services/portainer](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/portainer)

## Stack Info
Docker containers in this stack
* Portainer

## Configuration
* Traefik reverse proxy locations are configured with labels

```
$ tree .
.
├── docker-stack.yml
└── secrets
    └── portainer_admin_password.txt

2 directories, 2 files
```

## References
* https://github.com/veerendra2/raspberrypi-homeserver/issues/1