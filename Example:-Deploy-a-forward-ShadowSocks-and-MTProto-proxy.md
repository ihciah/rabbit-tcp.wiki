In this example, I will show you how to deploy a forward shadowsocks server using docker-compose.

The forward shadowsocks means that:
```
[Your devices]---[Your server in blocked area]--(NotCN)--[Your rabbit server]---[Your shadowsocks server]---[Destination]
                                              --(CN)--[Destination]
```

It will provide a Telegram MTProto and a shadowsocks for you. The requests to shadowsocks will be routed directly(for domains and ip inside China), or to rabbit-tcp and then remote shadowsocks server.


***


Save the following two files and edit:
- YOUR-FORWARD-SS-PASSWORD
- YOUR-MTPROXY-TOKEN
- YOUR-SS-ENCRYPTION
- YOUR-SS-PASSWORD
- YOUR-RABBIT-PASSWORD
- YOUR-RABBIT-ADDR
- YOUR-SS-ADDR

Here is an example:
- YOUR-FORWARD-SS-PASSWORD: mypassw0rd
- YOUR-MTPROXY-TOKEN: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
- YOUR-SS-ENCRYPTION: chacha20-ietf-poly1305
- YOUR-SS-PASSWORD: myshadows0cks
- YOUR-RABBIT-PASSWORD: dogdogismyrabbitpassw0rd
- YOUR-RABBIT-ADDR: 47.100.100.1:9891
- YOUR-SS-ADDR: 47.100.100.1:8388

`config.json`:
```json
{
  "inbounds": [
    {
      "port": 8388,
      "protocol": "shadowsocks",
      "settings": {
        "method": "chacha20-ietf-poly1305",
        "password": "YOUR-FORWARD-SS-PASSWORD"
      }
    },
    {
      "tag": "tg-in",
      "port": 443,
      "protocol": "mtproto",
      "settings": {
        "users": [{"secret": "YOUR-MTPROXY-TOKEN"}]
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "shadowsocks",
      "tag": "shadowsocks",
      "settings": {
        "servers": [
          {
            "address": "rabbit",
            "method": "YOUR-SS-ENCRYPTION",
            "password": "YOUR-SS-PASSWORD",
            "port": 8388
          }
        ]
      }
    },
    {
      "protocol": "mtproto",
      "tag": "tg-out",
      "settings": {},
      "proxySettings": {
        "tag": "shadowsocks"
      }
    },
	{
      "protocol": "freedom",
      "settings": {},
      "tag": "direct"
    }
  ],
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "rules": [
      {
        "type": "field",
        "inboundTag": ["tg-in"],
        "outboundTag": "tg-out"
      },
      {
        "type": "field",
        "domain": [
          "geosite:cn"
        ],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "ip": [
          "geoip:cn",
          "geoip:private"
        ],
        "outboundTag": "direct"
      }
    ]
  }
}
```

`docker-compose.yml`:
```yaml
version: '2'
services:
  v2ray:
    image: v2ray/official
    container_name: v2ray
    restart: always
    volumes:
      - ./config.json:/etc/v2ray/config.json:ro
    links:
      - rabbit
    depends_on:
      - rabbit
    ports:
      - "18388:8388/tcp"
      - "18388:8388/udp"
      - "1443:443/tcp"
      - "1443:443/udp"
  rabbit:
    image: ihciah/rabbit
    container_name: rabbit_for_v2ray
    restart: always
    environment:
      - MODE=c
      - PASSWORD=YOUR-RABBIT-PASSWORD
      - RABBITADDR=YOUR-RABBIT-ADDR
      - LISTEN=:8388
      - DEST=YOUR-SS-ADDR
      - TUNNELN=4
      - VERBOSE=2
```