The `googleDevice.json` file provides configuration of the devices that this application manages. This includes:

1. Metadata about each device, as defined by [Google's Devices](https://developers.google.com/actions/smarthome/guides/).
2. Mapping of [Google Traits](https://developers.google.com/actions/smarthome/traits/) and their exposed Commands and States to MQTT topics.
3. Value mappings that allow for dynamic configuration of value and type conversions from and to MQTT to Google Actions values.

## Metadata
Metadata generally follows the same structure that Google expects to be returned by a [SYNC intent](https://developers.google.com/actions/smarthome/create#provide-fulfillment), with a few changes.

    {
      "id": "zway/diningRoom/diningRoomLight",
      "type": "action.devices.types.LIGHT",
      "willReportState": false,
      "roomHint": "Dining Room",
      "name": {
        "defaultNames": [],
        "name": "dining room light",
        "nicknames": []
      },
      "deviceInfo": {
        "manufacturer": "HomeSeer",
        "model": "WSD100+",
        "hwVersion": "1.0",
        "swVersion": "1.0"
      },
      "traits": [
        {
          "trait": "action.devices.traits.OnOff",
          "attributes": null,
          "commands": { "action.devices.commands.OnOff": { "on": "zway/diningRoom/diningRoomLight/set" } },
          "state": {
            "on": {
              "topic": "zway/diningRoom/diningRoomLight",
              "googleType": "bool",
              "valueMap": null
          }
        }
      ]
    }

Changes include:

1. "traits" is an array of objects instead of trait names. Details are covered below, but this structure also configures all of the details of MQTT to Google Actions API mappings.
2. "attributes" moves under "traits", as they are tied to the trait exposed. This lets us distinguish between attributes exposed by one trait or another, instead of them all being jumbled into a single structure.

The rest is a one to one mapping of the Google Actions API SYNC contract. ID is an internal identifier, but its recommended to use some base MQTT topic here.

## Traits
A device specifies what "traits" it exposes, as per the [Google Traits](https://developers.google.com/actions/smarthome/traits/) specification. These traits in turn specify what Commands the device supports, and what State it exposes, and Attributes that are specific to the trait (specifically currently used for Modes, Toggles, and CameraStreams).

### Attributes
Attributes share the same schema as the Google Actions API contract. They are just split up per trait. Please see the [trait documentation](https://developers.google.com/actions/smarthome/traits/) for what you might need to put here. It is NULL by default for most traits, as it isn't needed.

### Commands
Commands is a mapping of command name to the command parameters that it supports, and the MQTT topic that it translates to.

    "commands": { "action.devices.commands.OnOff": { "on": "zway/diningRoom/diningRoomLight/set" } }

In the above example, the command "action.devices.commands.OnOff" supports a parameter, "on". When an EXECUTE intent arrives with this command and parameter, it will look up the correct MQTT topic assigned here, and pass the value through as an MQTT message to that topic. Note that complex params, such as "currentModeSettings" of the [modes trait](https://developers.google.com/actions/smarthome/traits/modes), the structure is flattened and "." delimited:

    "commands": { "action.devices.commands.SetModes": { "updateModeSettings.input source": "someTopic/set" } }

