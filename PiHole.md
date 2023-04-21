# Pihole
> https://pi-hole.net/
> 
> Blog: https://veerendra2.github.io/pihole-dhcp-relay/

| | |
| ---------------------------------------------------------------------------- | -------------------------- |
| Default Credentials                                                               | - Username: `admin`<br/>- Password: [`changeme`](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/pihole/secrets/pihole_admin_password.txt) |
| Traefik Reverse Proxy Location | `/admin` |

***

* Docker swarm stack [services/pihole](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/pihole)
* Pre ansible tasks [tasks/pihole.yml](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/tasks/pihole.yml) which are required to run before deploying the service, covers steps mentioned in [docker-pi-hole#installing-on-ubuntu-or-fedora](https://github.com/pi-hole/docker-pi-hole#installing-on-ubuntu-or-fedora))

## Stack Info
Docker containers in this stack
* Pihole

## Configuration
* Traefik reverse proxy locations are configured with labels

| Config | Description |
| ------ | ----------- |
| [services/pihole/.env](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/pihole/.env_pihole) | Pihole configuration |
| [services/pihole/pihole/custom.list](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/pihole/pihole/custom.list) | Custom DNS entries |

```
cd services/pihole
$ tree .
.
├── docker-stack.yml
├── pihole
│   └── custom.list
└── secrets
    └── pihole_admin_password.txt

3 directories, 3 files
```

## References
* https://github.com/veerendra2/raspberrypi-homeserver/issues/10
* https://github.com/veerendra2/raspberrypi-homeserver/issues/5
* https://github.com/veerendra2/raspberrypi-homeserver/issues/34#issuecomment-1326855064
