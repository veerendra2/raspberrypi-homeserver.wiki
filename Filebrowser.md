# File Browser
> https://github.com/filebrowser/filebrowser

| | |
| ---------------------------------------------------------------------------- | -------------------------- |
| Default credentials                                                              | - Username: `admin` <br/> - Password: `admin` |
| Traefik reverse Proxy Location | `/filebrowser` |
***

* Docker swarm stack [services/filebrowser](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/filebrowser)

## Stack Info
Docker containers in this stack
* File Browser

## Configuration
| Config | Description |
| ------ | ----------- |
| [services/filebrowser/.env_filebrowser](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/filebrowser/.env_filebrowser) | Filebrowser configuration |

```
cd services/filebrowser
$ tree .
.
└── docker-stack.yml

1 directory, 1 file
```

## References
* https://github.com/veerendra2/raspberrypi-homeserver/issues/9
* https://github.com/veerendra2/raspberrypi-homeserver/issues/30