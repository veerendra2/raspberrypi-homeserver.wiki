# Jellyfin

>* https://jellyfin.org/
>* https://jellyfin.org/clients/

| | |
| ---------------------------------------------------------------------------- | -------------------------- |
| Default Credentials                                                             | No (Signup on first start) |
| Reverse Proxy Location | `/jellyfin` |
***

* Docker swarm stack [apps/jellyfin/docker-compose.yml](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/jellyfin)

## Stack Info
Docker containers in this stack
* Jellyfin

## Configuration
| Location                                                                                                                                  | Description                                                                                                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [services/jellyfin/config/system.xml#L5](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/jellyfin/config/system.xml#L5)   | - Enable metrics <br/> - Refer [issues/34#issuecomment-1321346366](https://github.com/veerendra2/raspberrypi-homeserver/issues/34#issuecomment-1321346366) for more info)                                                                             |
| [services/jellyfin/config/network.xml#L6](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/jellyfin/config/network.xml#L6) | Set base url | 

```
$ cd jellyfin
$ tree .
.
├── config
│   ├── network.xml
│   └── system.xml
└── docker-stack.yml

2 directories, 3 files
```

## References
* https://github.com/veerendra2/raspberrypi-homeserver/issues/8
* https://github.com/veerendra2/raspberrypi-homeserver/issues/18
* https://github.com/veerendra2/raspberrypi-homeserver/issues/34#issuecomment-1321346366