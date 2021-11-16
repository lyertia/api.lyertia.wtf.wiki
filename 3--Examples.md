### Examples
***
- **Default**
  - `GET /api/default/:game?auth=AUTH_KEY&host=HOST_IP&port=HOST_PORT`
  - Result:
 ```json
{
  "success":true,
  "name":"RedMC Network",
  "map":"PocketMine-MP",
  "password":false,
  "maxPlayers":80,
  "online":48,
  "connect":"play.redmc.me:19132",
  "ping":31
}
```
***
- **All**
    - `GET /api/all/:game?auth=AUTH_KEY&host=HOST_IP&port=HOST_PORT`
    - Result:
 ```json
{
  "name":"RedMC Network",
  "map":"PocketMine-MP",
  "password":false,
  "maxPlayers":80,
  "online":7,
  "connect":"play.redmc.me:19132",
  "ping":0,
  "players":[
    {
      "name":"baydiktir01",
      "raw":{

      }
    },
    {
      "name":"MochaMarker3018",
      "raw":{

      }
    },
    {
      "name":"AngaraMessi6109",
      "raw":{

      }
    },
    {
      "name":"Jdjfhdndjf",
      "raw":{

      }
    },
    {
      "name":"OyunKonsolu27",
      "raw":{

      }
    },
    {
      "name":"eienvortex4",
      "raw":{

      }
    },
    {
      "name":"Escobaro34",
      "raw":{

      }
    }
  ],
  "info":{
    "gamespy":{
      "name":"RedMC Network",
      "map":"",
      "password":false,
      "raw":{
        "playerTeamInfo":{
          "":[
            {
              "player":"baydiktir01"
            },
            {
              "player":"MochaMarker3018"
            },
            {
              "player":"AngaraMessi6109"
            },
            {
              "player":"Jdjfhdndjf"
            },
            {
              "player":"OyunKonsolu27"
            },
            {
              "player":"eienvortex4"
            },
            {
              "player":"Escobaro34"
            }
          ]
        },
        "hostname":"RedMC Network",
        "gametype":"SMP",
        "game_id":"MINECRAFTPE",
        "version":"v1.17.10",
        "server_engine":"PocketMine-MP 4.0.0-BETA3+dev",
        "plugins":"PocketMine-MP 4.0.0-BETA3+dev: SG-Core 0.4.1; SkyBlock 0.4.4; DevTools 1.15.0+dev",
        "map":"SpawnPhoenix71",
        "numplayers":"7",
        "maxplayers":"80",
        "whitelist":"off",
        "hostip":"0.0.0.0",
        "hostport":"19132"
      },
      "maxplayers":80,
      "players":[
        {
          "name":"baydiktir01",
          "raw":{

          }
        },
        {
          "name":"MochaMarker3018",
          "raw":{

          }
        },
        {
          "name":"AngaraMessi6109",
          "raw":{

          }
        },
        {
          "name":"Jdjfhdndjf",
          "raw":{

          }
        },
        {
          "name":"OyunKonsolu27",
          "raw":{

          }
        },
        {
          "name":"eienvortex4",
          "raw":{

          }
        },
        {
          "name":"Escobaro34",
          "raw":{

          }
        }
      ],
      "bots":[

      ],
      "connect":"play.redmc.me:19132",
      "ping":68
    },
    "bedrock":{
      "name":"§cRed§fMC §7§k.§r §eTek blok ada",
      "map":"PocketMine-MP",
      "password":false,
      "raw":{
        "edition":"MCPE",
        "protocolVersion":"448",
        "mcVersion":"1.17.10",
        "serverId":"7045886646797236598",
        "gameMode":"Adventure",
        "nintendoOnly":false
      },
      "maxplayers":80,
      "players":7,
      "bots":[

      ],
      "connect":"play.redmc.me:19132",
      "ping":68
    }
  },
  "success":true
}
```
***
- **Free**
  - `GET /free/:game?host=HOST_IP&port=HOST_PORT`
  - Result:
 ```json
 {
     "maxPlayers":80,
     "online":6,
     "success":true
     }
  ```
***
- **Select**
    - `GET /api/select/:game?auth=AUTH_KEY&host=HOST_IP&port=HOST_PORT&online&maxPlayer`
    - Result:
 ```json
 {
  "success": true,
  "maxPlayers": 80,
  "online": 5
}
```