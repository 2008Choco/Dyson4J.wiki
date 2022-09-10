All Dyson fans make use of a local messaging protocol titled [MQTT](mqtt.org/), the internet standard for IoT communication across devices. Dyson's protocol is relatively simple and its MQTT topics are extremely easy to parse as it is sent in JSON format. This wiki documents the findings of Dyson MQTT messaging available to clients. Note however that Dyson4J makes every attempt to abstract away this messaging protocol in an object-oriented-friendly manner rather than exposing raw JSON content. This wiki exists as a way to publicly document the findings of the protocol as the library was developed over time.

# Message Topics
|                    Topic                   |                                          Description                                                |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `<product_code>/<username>/command`        | Used to send commands to the Dyson fan. See `/command` below.                                       |
| `<product_code>/<username>/status/current` | Used to receive messages from the fan pertaining to current state and environmental sensor data. See `/status/current` below. |

All message topics are prefixed with the Dyson fan's unique product code (Typically a 3-numbered sequence, possibly prefixed with an alphabetical character), and the plain-text username of the Dyson fan. Both the product code and username can be found on the fan's label at the front of the device as such:

![Dyson Fan Label](https://user-images.githubusercontent.com/10508906/189465706-31532c7d-1d47-4244-924f-c718bd65f451.png)

All message JSON payloads will be formatted with at least the following JSON:

```json
{
    "msg": "<message_id>",
    "time": "2022-09-10T02:45:00.000Z (ISO formatted date)"
}
```

Some messages may include (or require) additional key-value pairs, but **ALL** messages will include the `msg` id, and the `time` at which the message was dispatched.

# `/command`
Used to send commands to the Dyson fan. There are two supported message ids accepted on this topic

|        Message Id       |                                                       Description                                                        | 
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `STATE-SET`             | Changes the state of the fan's settings using an additional `"data"` object.                                             |
| `REQUEST-CURRENT-STATE` | Requests that the fan's MQTT server respond with two messages including the state of the fan, and the environmental sensor data |

## `STATE-SET`
Upon receiving this message, the Dyson fan will update the state of all settings included in the message's `data` object. An example message may look like this:

```json
{
    "msg": "STATE-SET",
    "time": "2022-09-10T02:45:00.000Z",
    "data": {
        "fmod": "FAN",
        "fnsp": "0080",
        ... etc ... All fields are optional
    }
}
```

All known message fields and values are as follows:

<table>
<thead>
  <tr>
    <th>Fan State Name</th>
    <th>Fan State ID</th>
    <th>Possible Values</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Fan Mode</td>
    <td>fmod</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>FAN</td>
            <td>The fan is enabled.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>The fan is disabled. Not running.</td>
          </tr>
          <tr>
            <td>AUTO</td>
            <td>The fan will automatically enable and disable according to environment temperature.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Fan Speed</td>
    <td>fnsp</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>0001</td>
            <td>The fan power is set to 1.</td>
          </tr>
          <tr>
            <td>0002</td>
            <td>The fan power is set to 2.</td>
          </tr>
          <tr>
            <td>...</td>
            <td>...</td>
          </tr>
          <tr>
            <td>0010</td>
            <td>The fan power is set to 10.</td>
          </tr>
          <tr>
            <td>AUTO</td>
            <td>The fan power will automatically adjust according to environment temperature.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Oscillation</td>
    <td>oson</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>ON</td>
            <td>The fan will oscillate left and right.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>The fan will point in a single direction.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Sleep Timer</td>
    <td>sltm</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>0 - 9999</td>
            <td>A value from 0 to 9,999 calculated in minutes. The time until the fan will automatically disable.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>The fan has no sleep timer enabled.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Monitor Air Quality</td>
    <td>rhtm</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>ON</td>
            <td>The fan will monitor air quality and particles.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>The fan will not monitor air quality.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Reset Filter State</td>
    <td>rsft</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>RSTF</td>
            <td>Reset the filter's lifetime. Used when the filter has been replaced.</td>
          </tr>
          <tr>
            <td>STET</td>
            <td>Do nothing. Yep. That's it. Nothing.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Air Quality Target</td>
    <td>qtar</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>0001</td>
            <td>Better air quality. Maintains extremely high air quality for those very sensitive to particles and pollutants.</td>
          </tr>
          <tr>
            <td>0003</td>
            <td>High. Maintains a higher air quality for those sensitive to particles and pollutants.</td>
          </tr>
          <tr>
            <td>0004</td>
            <td>Normal. Maintains "good" air quality for the average human.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Night Mode</td>
    <td>nmod</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>ON</td>
            <td>Night mode enabled. The fan's light indicator will dim unless interacted with.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>Night mode disabled. The fan's light indicator remains on.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Heat Mode</td>
    <td>hmod</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>HEAT</td>
            <td>The heater is enabled. Hot air is being blown.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>The heater is disabled. Cold air is being blown.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Focus Mode</td>
    <td>ffoc</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>ON</td>
            <td>Focus mode is enabled. Air will be blown in a straight line, focused towards its facing direction.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>Focus mode is disabled. Air will be diffused in a wide radius in front of the fan.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Temperature Limit</td>
    <td>hmax</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>2741 - 3101</td>
            <td>The temperature limit for heater mode, measured in Kelvin * 10.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>No temperature limit.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
</tbody>
</table>


## `REQUEST-CURRENT-STATE`
Upon receiving this message, the Dyson fan will respond with two messages on the `/status/current` topic (see below) including the fan's current state, as well as the fan's environmental sensor data. This message requires no additional data. An example message looks like the following:

```json
{
    "msg": "REQUEST-CURRENT-STATE",
    "time": "2022-09-10T02:45:00.000Z"
}
```

# `/status/current`
Used to receive messages from the Dyson fan after a `REQUEST-CURRENT-STATE` message on the `/command` channel (see above). Either one of two messages can be received on this channel.

## `CURRENT-STATE`
This message is sent by the MQTT server (the fan) when the `REQUEST-CURRENT-STATE` message has been sent on the `/command` channel.

```json
{
    "msg": "CURRENT-STATE",
    "time": "2022-09-10T02:45:00.000Z",
    "mode-reason": "PUI",
    "state-reason": "MODE",
    "dial": "OFF",
    "rssi": "-58",
    "product-state": {
        "fmod": "FAN",
        "fnst": "FAN",
        "fnsp": "0005",
        "qtar": "0003",
        "oson": "OFF",
        "rhtm": "ON",
        "filf": "0000",
        "ercd": "NONE",
        "nmod": "OFF",
        "wacd": "FLTR",
        "hmod": "OFF",
        "hmax": "2980",
        "hsta": "OFF",
        "ffoc": "OFF",
        "tilt": "OK"
    },
    "scheduler": {
        "srsc": "1ff4",
        "dstv": "0001",
        "tzid": "0001"
    }
}
```

Additional values in the root object are described as follows:

<table>
<thead>
  <tr>
    <th>Name</th>
    <th>Key</th>
    <th>Possible Values</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>???</td>
    <td>mode-reason</td>
    <td>???</td>
  </tr>
  <tr>
    <td>???</td>
    <td>state-reason</td>
    <td>???</td>
  </tr>
  <tr>
    <td>???</td>
    <td>dial</td>
    <td>???</td>
  </tr>
  <tr>
    <td>???</td>
    <td>rssi</td>
    <td>???</td>
  </tr>
</tbody>
</table>

Most values under `product-state` are covered under the known values table declared above under `STATE-SET`, but other states not yet described are as follows:

<table>
<thead>
  <tr>
    <th>Fan State Name</th>
    <th>Fan State ID</th>
    <th>Possible Values</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Remaining Filter Life</td>
    <td>filf</td>
    <td>0 - 9999, value calculated in hours. The amount of time remaining until the filter needs replacing.</td>
  </tr>
  <tr>
    <td>Error Code</td>
    <td>ercd</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>02C0</td>
            <td>Operating as normal.</td>
          </tr>
          <tr>
            <td>02C9</td>
            <td>Operating as normal.</td>
          </tr>
          <tr>
            <td>NONE</td>
            <td>(Misleading name). Air purifier filter needs replacing.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Warning Code</td>
    <td>wacd</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>NONE</td>
            <td>Operating as normal</td>
          </tr>
          <tr>
            <td>FLTR</td>
            <td>Air purifier filter needs replacing</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>???</td>
    <td>hsta</td>
    <td>???</td>
  </tr>
  <tr>
    <td>???</td>
    <td>tilt</td>
    <td>???</td>
  </tr>
</tbody>
</table>

Values under the `scheduling` object are not yet well defined.

<table>
<thead>
  <tr>
    <th>Scheduler Name</th>
    <th>Scheduler ID</th>
    <th>Possible Values</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>???</td>
    <td>srsc</td>
    <td>???</td>
  </tr>
  <tr>
    <td>???</td>
    <td>dstv</td>
    <td>???</td>
  </tr>
  <tr>
    <td>???</td>
    <td>tzid</td>
    <td>???</td>
  </tr>
</tbody>
</table>

## `ENVIRONMENTAL-CURRENT-SENSOR-DATA`
This message is sent by the MQTT server (the fan) when the `REQUEST-CURRENT-STATE` message has been sent on the `/command` channel.

```json
{
    "msg": "ENVIRONMENTAL-CURRENT-SENSOR-DATA",
    "time": "2022-09-10T02:45:00.000Z",
    "data": {
        "tact": "2974",
        "hact": "0053",
        "pact": "0000",
        "vact": "0004",
        "sltm": "OFF"
    }
}
```

Values found under the `data` object are described as follows:

<table>
<thead>
  <tr>
    <th>Name</th>
    <th>ID</th>
    <th>Possible Values</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Current Temperature</td>
    <td>tact</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>0000 - 9999</td>
            <td>A value from 0 - 9,999, the temperature measured in Kelvin * 10.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>The temperature monitor is disabled.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Relative Humidity</td>
    <td>hact</td>
    <td>0000 - 0100 (a percentage value)</td>
  </tr>
  <tr>
    <td>Particles</td>
    <td>pact</td>
    <td>0000 - 9999</td>
  </tr>
  <tr>
    <td>Volatile Compounds</td>
    <td>vact</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>0000 - 9999</td>
            <td>A value from 0 - 9,999, the amount of volatile compounds in the air.</td>
          </tr>
          <tr>
            <td>INIT</td>
            <td>The volatile compounds system is still initializing and does not yet have any data.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
  <tr>
    <td>Sleep Timer</td>
    <td>sltm</td>
    <td>
        <table>
        <thead>
          <tr>
            <th>Value</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>0000 - 9999</td>
            <td>A value from 0 - 9,999, the remaining amount of time (in minutes) before the fan turns off.</td>
          </tr>
          <tr>
            <td>OFF</td>
            <td>There is no active sleep timer.</td>
          </tr>
        </tbody>
        </table>
    </td>
  </tr>
</tbody>
</table>