# Raspberry Pi Homeserver
All apps are deployed with `docker-compose`

## Networking
```
                                   +----------------------------------------------+                 
                                   |                                +---------+   |                  
\                   /              |                                | App 1   |   |                 
 \                 /               |                       +------- |         |   |                 
  \               /                |                       |        |         |   |                 
   \             /                 |     +---------+       |        +---------+   |                 
    \           /                  |     |         |       |        +----------+  |                 
     \         /                   |     |  Nginx  |       |        |          |  |                 
  +---------------+                |     |  Proxy  |-------|------- | App 2    |  |                 
  |  WLAN Router  |                |     |         |       |        |          |  |                 
  |               | -------------- |     |         |       |        +----------+  |                 
  +---------------+                |     +---------+       |        +----------+  |                 
                                   |                       |        |          |  |                 
                                   |                       +------- | App n    |  |                 
                                   |                                |          |  |                 
                                   |                                +----------+  |                 
                                   |              Raspberry Pi                    |                 
                                   +----------------------------------------------+                 

```
## Nginx
Acts as proxy for all application, configured with self-signed certificate for local access inside LAN. 
## Homer
Homer is for landing page which all apps are bookmarked and can easily access
## Monitoring
Prometheus + Grafana stack use for monitoring Pi resources and also monitors internet speed periodically 
## Portainer
A docker UI management too to manage docker containers
## PiHole
LAN wide ad-blocking