# Nextcloud
> https://nextcloud.com/

| | |
| ---------------------------------------------------------------------------- | -------------------------- |
| Enable [userns-remap](https://docs.docker.com/engine/security/userns-remap/) | Yes           |
| Default Credentials                                                              | - Username: [`admin`](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/apps/nextcloud/secrets/nextcloud_admin_user.txt) <br/>- Password: [`changeme`](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/apps/nextcloud/secrets/nextcloud_admin_password.txt)  |
| Reverse Proxy Location | `/nextcloud` |
***

* Docker compose project [apps/nextcloud](https://github.com/veerendra2/raspberrypi-homeserver/tree/main/apps/nextcloud)
* Ansible tasks [tasks/nextcloud.yml](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/tasks/nextcloud.yml)

## Stack Info
Below are the docker containers deployed with `docker-compose.yml`
* Nextcloud
* Postgresql
* Redis

## Configuration
| Config | Description |
| ------ | ----------- |
| [apps/nextcloud/.env_nextcloud](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/apps/nextcloud/.env_nextcloud) | Nextcloud configuration |
| [apps/nextcloud/.env_postgres](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/apps/nextcloud/.env_postgres) | Postgresql configuration |
| [apps/nextcloud/docker-compose.yml#L38](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/apps/nextcloud/docker-compose.yml#L38) | Directory mount configuration |
| [apps/nginx/locations/nextcloud.conf](https://github.com/veerendra2/raspberrypi-homeserver/blob/main/apps/nginx/locations/nextcloud.conf) | Nginx reverse proxy config |

## References
* https://github.com/veerendra2/raspberrypi-homeserver/issues/7
* https://github.com/veerendra2/raspberrypi-homeserver/issues/25
