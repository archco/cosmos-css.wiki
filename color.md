## Summary
js > lib > color  
javascript color utilities.

## functions
### Color.hexToRgb()
Hex color convert to RGB array.
- Syntax
```
  Color.hexToRgb(hex);
```
- Parameter
  - hex: string, hex value of color.
- Return
  - **array** (e.g. [255, 255, 255]) or **null**

### Color.rgbToHex()
RGB values convert to hex color string.
- Syntax
```
  Color.rgbToHex(red, green, blue);
```
- Parameters
  - red: number, red value (0~255)
  - green: number, green value (0~255)
  - blue: number, blue value (0~255)
- Return
  - **string** (e.g. "#FFFFFF")

### Color.lightness()
get RGB color's lightness value.
> Reference links  
https://www.w3.org/TR/AERT#color-contrast  
https://en.wikipedia.org/wiki/HSL_and_HSV#Lightness

- Syntax
```
  Color.lightness(color);
```
- Parameter
  - color: **string** (e.g. "#F00") or **array** (e.g. [255,0,0])
- Return
  - **number** (0 ~ 255)

