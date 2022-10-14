# Request Server List & Filter Results
## Request Parameters
**Example Request:** `https://api.breakblocks.com/api/v1.0/servers/find?version=1.19.2&limit=2&minPlayers=10`


| Parameter     | Description |
| ------------- | ------------- |
| limit | Limit the number of results returned by the API |
| maxPlayers | Filter results for servers with the maximum number of players online. |
| minPlayers | Filter results for servers with the minimum number of players online. |
| version | Version filter, accepts glob regular expressions (* = wildcard, ? = single wildcard) |

## Example Results
    {
        "filters": {
            "version": "1.19.2",
            "limit": 2,
            "minPlayers": 10
        },
        "results": [
            {
                "ip": "172.16.1.162",
                "port": 25565,
                "version": "1.19.2",
                "motd": "A Minecraft server",
                "players": {
                    "online": 10,
                    "max": 70
                }
            },
            {
                "ip": "172.16.34.176",
                "port": 25566,
                "version": "1.19.2",
                "motd": "Another Minecraft server",
                "players": {
                    "online": 12,
                    "max": 64
                }
            }
        ]
    }