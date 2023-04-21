# Nextcloud
> https://nextcloud.com/

| | |
| ---------------------------------------------------------------------------- | -------------------------- |
| Default Credentials                                                              | - Username: [`admin`](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/nextcloud/secrets/nextcloud_admin_user.txt) <br/>- Password: [`changeme`](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/nextcloud/secrets/nextcloud_admin_password.txt)  |
| Traefik reverse Proxy Location | `/nextcloud` |
***

* Docker compose project [services/nextcloud](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/services/nextcloud)

## Stack Info
Docker containers in this stack
* Nextcloud

## Configuration
| Config | Description |
| ------ | ----------- |
| [services/nextcloud/.env_nextcloud](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/services/nextcloud/.env_nextcloud) | Nextcloud configuration |

```
$ tree .
.
├── docker-stack.yml
└── secrets
    ├── nextcloud_admin_password.txt
    └── nextcloud_admin_user.txt

2 directories, 3 files
```

## References
* https://github.com/veerendra2/raspberrypi-homeserver/issues/7
* https://github.com/veerendra2/raspberrypi-homeserver/issues/25
