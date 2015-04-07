All of the options available for BFF are defined in the configuration file.  BFF comes with an example file called `config.json`.  As the file name suggests, this is a JSON file.  The available options are described below.

| Name | Type | Required | Description|
|:----:|:----:|:--------:|:-----------|
| `"listen type"` | string | Yes | The type of socket on which to listen for hits.  Only `"unix"` and `"tcp"` are allowed.<br>**Note:** Windows does not support Unix sockets. |
| `"listen address"` | string | Yes | The address on which to listen for hits.<br>For **Unix** sockets, this is the absolute path to the socket file descriptor.<br>For **TCP** sockets, this is a `:` followed by the port number. |
| `"dashboard address"` | string | No | The address on which to set up the dashboard server.  If blank, the dashboard server will not be started. |
| `"log"` | string | No | The path of the file in which to write logs. |
| `"accepted sources"` | array | No | The array of addresses to accept hit requests from.  For TCP sockets, this prevents hit requests from unknown sources.  This has no effect on Unix sockets. |
| `"directions"` | array | Yes | The array of direction objects.  See below for a description of the fields in each object. |

## Directions

The most important part of the configuration file is where you define your directions.  A direction is type of data that you want to throttle.  Examples of directions include a username, a password or an IP address.

| Name | Type | Required | Description|
|:----:|:----:|:--------:|:-----------|
| `"name"` | string | Yes | The name associated with a direction. |
| `"type"` | string | Yes | The type of data to be tracked.  Any data of different type will be rejected.  Allowed values are `"string"` and `"int32"`. |
| `"window size"` | number | Yes | The size of the sliding window in seconds.  The sliding window is the duration for which we track a hit. |
| `"max hits"` | number | Yes | The maximum number of allowed hits within the sliding window. |
| `"clean up time"` | number | No | The duration between garbage collection sessions.  If unset, it will use the default of 5 seconds. |
| `"max tracked"` | number | No | The maximum number of unique values to track.  If unset, there is no limit.  It is not recommended to use this option unless resource usage is very high.  BFF is capable of tracking millions of values without exhausting memory. |

## Example

```json
{
  "listen type": "unix",
  "listen address": "/tmp/bff.sock",
  "dashboard address": ":3000",
  "directions": [
    {
      "name": "password",
      "type": "string",
      "window size": 10.2,
      "max hits": 3
    },
    {
      "name": "id",
      "type": "int32",
      "window size": 3,
      "max hits": 3
    }
  ]
}
```