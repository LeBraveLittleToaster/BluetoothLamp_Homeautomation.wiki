Base Protokoll:

```jsonc
{
  isOn: boolean,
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