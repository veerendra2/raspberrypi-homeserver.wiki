# Torrent Stack
> * https://www.wireguard.com/
> * https://www.qbittorrent.org/
> * https://radarr.video/


| Info                                                                         | Status                                                                                                                                      |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Default Credentials for qbittorrent and radarr  | None |
| Traefik Reverse Proxy Location | - `/qbittorrent` <br/> - `/radarr`

* Docker swarm stack [services/torrent](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/torrent)

## Stack Info
Docker containers in this stack
* Wireguard
* qBittorrent
* Radarr

## Configuration

```
$ cd services/portainer
$ tree .
.
├── docker-stack.yml
└── secrets
    └── portainer_admin_password.txt

1 directory, 2 files

```
## References
* https://github.com/veerendra2/raspberrypi-homeserver/issues/62
* https://veerendra2.github.io/wireguard-qbittorrent-docker-swarm-1/
* https://veerendra2.github.io/wireguard-qbittorrent-docker-swarm-2/