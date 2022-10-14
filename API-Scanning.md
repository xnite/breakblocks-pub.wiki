# Request Scan
## Request Parameters
**Example Request:** `https://api.breakblocks.com/api/v1.0/scan/queue?target=192.168.0.0/24,192.168.3.0/24`

| Parameter | Description |
| --------- | ----------- |
| key\*\* | API key for advanced requests
| maxPlayers\*\* | Filter for only servers with no more than this number of players online. |
| minPlayers\*\* | Filter for only servers with no less than this number of players online. |
| ports\* | Port range to scan (eg- `25565-25566`) |
| target\* | Comma separated list of target IP address ranges in CIDR format (eg- `192.168.0.0/24,192.168.1.0/24`) |
| threads\*\* | Queue up multiple scan threads. |
| regions\*\* | Queue your scan in specific regions |
| version\*\* | Filter by version with glob regular expression |


**Legend:**<br>
\*: Includes some, optional, advanced features that require a key.<br>
\*\*: Requires a key

## Example Return
```json
{
    "queue": {
        "status": "queued",
        "position": 1,
        "regions": [ "EU", "NA" ],
        "targets": [
            "192.168.0.0/24",
            "192.168.1.0/24"
        ],
        "threads": 2
    },
    "taskID": "AA12-BB34-CC56-DD78",
    "live": {
       "token": "A12B-C23D-E45F-G67H",
       "socket": "wss://ws.breakblocks.com/live"
    }
}
```
### Live Data Socket
#### Example Scan Results WebSocket data
```json
{"ip": "192.168.0.172", "port", 25565, "version": "1.19.2", "players": { "online": 10, "max": 70 }, "motd": "A Minecraft server"}
{"ip": "192.168.1.156", "port", 25566, "version": "1.19.2", "players": { "online": 12, "max": 64 }, "motd": "Another Minecraft server"}
```

When the scan is finished you will get this message then the websocket connection will close.
```json
{ "taskID": "AA12-BB34-CC56-DD78", "queue": { "status": "complete" } }
```