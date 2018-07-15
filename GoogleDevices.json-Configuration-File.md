The `googleDevice.json` file provides configuration of the devices that this application manages. This includes:

1. Metadata about each device, as defined by [Google's Devices](https://developers.google.com/actions/smarthome/guides/).
2. Mapping of [Google Traits](https://developers.google.com/actions/smarthome/traits/) and their exposed Commands and States to MQTT topics.
3. Value mappings that allow for dynamic configuration of value and type conversions from and to MQTT to Google Actions values.

## Metadata
Metadata generally follows the same structure that Google expects to be returned by a SYNC intent, with a few changes.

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
          "commands": { "action.devices.commands.OnOff": { "on": "zway/diningRoom/diningRoomLight/set" } },
          "state": {
            "on": {
              "topic": "zway/diningRoom/diningRoomLight",
              "googleType": "bool",
              "valueMap": 
          }
        }
      ]
    }