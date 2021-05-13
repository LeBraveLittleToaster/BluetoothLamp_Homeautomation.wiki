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

tbd
