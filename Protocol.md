# Commands to the BW16

### Syntax
```
0x02 [command_code] [command_parameters] 0x03
```

**Command codes:**
| Code (In ASCII) | Command    |
| ----            | -------    |
| s               | **S**can   |
| g               | **G**et    |
| d               | **D**eauth |
| w               | **W**ifi   |

### Commands:

**Scan:**

Scans for the given amount of time in milliseconds. If no time is sent, it scans for 5 seconds.
```
0x02 0x73 [milliseconds] 0x03
```

**Get:**

Lists networks from a scan
```
0x02 0x67 0x03
```
Output:
```
0x02 0x69 [number_of_networks_incoming] 0x03 (0x02 0x6E [network_index] 0x1D [network_name] [mac_address] [frequency] 0x03)...
```

**Deauth:**

Starts the deauthentication task for the given network index
```
0x02 0x64 [network_index] 0x03
```

**Wifi:**

Starts wifi access point with a given web portal. Set index to 0 to turn it off
```
0x02 0x77 [web_portal_index] 0x03
```

# Commands to the Flipper Zero

**Credentials:**

Sends the credentials to the flipper zero
```
0x02 0x63 0x1D [username] 0x1D [password] 0x03
```