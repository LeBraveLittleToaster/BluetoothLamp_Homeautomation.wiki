# Base Protokoll:

```jsonc
{
  type: "MODE | ON_OFF",
  data: see below
}
```
<br/>

# Modes (data field content)

## DATA
```jsonc
{
  mode_id: int, // (0-255)
  color: {  
    h: int, // (0-255)
    s: int, //(0-255)
    v: int, // (0-255)
    brightness: int // (0-255)
  },  
  options: {
    // ...
  }
}
```

## ON_OFF
``` jsonc
{
  is_on: false
}
```

## Modes

### IDs (reserved means exist but not implemented)
0. reserved
1. SolidColor (einfarbig)
2. SingleColorPulse
3. reserved
4. reserved
5. reserved
6. reserved
7 - 255. empty

#### 1. SolidColor
Simple plain color from HSV color palette without additional effects
``` jsonc
{
  color: {
    h : int (0-255) //hue (HSV)
    s : int (0-255) //saturation(HSV)
    v : int (0-255) //value (HSV)
    brightness : int (0-255) //brightness
  },
  options: {}
}
```
#### 2. SingleColorPulse
One color that Pulse in a brightness range with a fixed color and variable speed
``` jsonc
{
  color: {
    h : int (0-255) //hue (HSV)
    s : int (0-255) //saturation(HSV)
    v : int (0-255) //value (HSV)
    brightness : int (0-255) //brightness,
  },
  options: {
    brightness_start : int (0-255), //brightness_lower_bound
    brightness_end : int (0-255), //brightness_upper_bound
    speed : int (0-255)
  }
}
```