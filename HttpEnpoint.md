# Endpoint Paths

## Modes

All mode related requests (Set mode for device)

### Set Device Mode

METHOD: POST
URL: /mode/<string:device_uuid>/set

```jsonc
{
  mode: {
    [Serialized Mode, see modes.py](https://github.com/LeBraveLittleToaster/BluetoothLamp_Homeautomation/blob/master/services/mqtt_stripper/strips/db/modes.py)
}
}
```

## Mood

All Mood related requests (Adding mood, assigning Manipulators, delete)

tbd.

## Device

All device related requests (adding new, modifying, deleting)

###

```jsonc

```


# Endpoint Objects

## Modes

### SolidColorMode

