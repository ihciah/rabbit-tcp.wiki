# Server Deployment
## Using docker and docker compose
`docker-compose-server.yml` ([Link](https://github.com/ihciah/rabbit-tcp/raw/master/docker-compose-server.yml))
```
rabbit-server:
  image: ihciah/rabbit
  ports:
    - "$RABBIT_PORT:9891/tcp"
  environment:
    - MODE=s
    - PASSWORD=$RABBIT_PASSWORD
    - RABBITADDR=:9891
    - VERBOSE=2
  restart: always
```
`docker-compose -f docker-compose-server.yml up -d`
### How to Upgrade to the latest version
1. `docker pull ihciah/rabbit`
2. `docker-compose -f docker-compose-server.yml up -d` 

## Using release binary
Download form [releases](https://github.com/ihciah/rabbit-tcp/releases)

`./rabbit --help`

## Using source code
`go get github.com/ihciah/rabbit-tcp/cmd/rabbit.go`


# Client Deployment
## Using docker and docker compose
`docker-compose-client.yml` ([Link](https://github.com/ihciah/rabbit-tcp/raw/master/docker-compose-client.yml))
```
rabbit-client:
  image: ihciah/rabbit
  ports:
    - "$CLIENT_LISTEN_PORT:9892/tcp"
  environment:
    - MODE=c
    - PASSWORD=$RABBIT_PASSWORD
    - RABBITADDR=$RABBIT_ADDR
    - LISTEN=:9892
    - DEST=$SERVICE_ADDR
    - TUNNELN=6
    - VERBOSE=2
  restart: always
```
`docker-compose -f docker-compose-client.yml up -d`
### How to Upgrade to the latest version
1. `docker pull ihciah/rabbit`
2. `docker-compose -f docker-compose-client.yml up -d` 

## Using release binary
Download form [releases](https://github.com/ihciah/rabbit-tcp/releases)

`./rabbit --help`

## Using source code
`go get github.com/ihciah/rabbit-tcp/cmd/rabbit.go`

## Using plugin
Note that this deployment method is for ShadowSocks client only(including its derivative projects that support [SIP003](https://shadowsocks.org/en/spec/Plugin.html)).

Download from [rabbit-plugin releases](https://github.com/ihciah/rabbit-plugin/releases)

Fill in ShadowSocks client configuration(Take ShadowSocks Windows as an example)
- Server Addr: Rabbit TCP service ip/domain
- Server Port: Rabbit TCP service port
- Password: ShadowSocks password
- Encryption: ShadowSocks Encryption
- Plugin Program: The binary filename(without .exe)
- Plugin Options: `serviceAddr=SHADOWSOCKS_ADDR;password=RABBIT_PASSWORD;tunnelN=4`
  - SHADOWSOCKS_ADDR is ShadowSocks server address(ip:port or domain:port), for example: 10.10.10.10:443
  - RABBIT_PASSWORD is Rabbit TCP password
  - Modify tunnelN to change count of physical connections