## Summary
> [js/lib/cosmos.js](https://github.com/archco/cosmos-css/blob/master/src/cosmos/js/lib/color.js)

javascript color utilities.

### Usage
* If want import as library in webpack modules.
```javascript
import { Color } from 'cosmos-css';

let value = Color.lightness('#fff');
```
* If want call it via window.Comos object.
```javascript
// In your app.js (webpack entry file)
import Cosmos from 'cosmos-css';
window.Cosmos = Cosmos;
...
// and call Color
let color = Cosmos.Color.contrast('#6699CC');
```

## Static Methods
### hexToRgb
Hex color convert to RGB array.
- Syntax
```javascript
  Color.hexToRgb(hex);
```
- Parameter
  - hex: string, hex value of color.
- Return
  - **array** (e.g. [255, 255, 255]) or **null**

### rgbToHex
RGB values convert to hex color string.
- Syntax
```javascript
  Color.rgbToHex(red, green, blue);
```
- Parameters
  - red: number, red value (0~255)
  - green: number, green value (0~255)
  - blue: number, blue value (0~255)
- Return
  - **string** (e.g. "#FFFFFF")

### lightness
get RGB color's lightness value.
> Reference links  
https://www.w3.org/TR/AERT#color-contrast  
https://en.wikipedia.org/wiki/HSL_and_HSV#Lightness

- Syntax
```javascript
  Color.lightness(color);
```
- Parameter
  - color: **string** (e.g. "#F00") or **array** (e.g. [255,0,0])
- Return
  - **number** (0 ~ 255)

### contrast
return contrast color
> If use contrast method in scss, use function `getContrast($color, $dark, $light)`
[source](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_color-set.scss#L36)

* Syntax
```javascript
  Color.contrast(color[, dark, light]);
```
* Parameters
  * color: **string** (e.g. "#F00") or **array** (e.g. [255,0,0])
  * dark: (optional)**string**, default of dark color (default value: '#000000')
  * light: (optional)**string**, default of light color (default value: '#FFFFFF')
* Return
  * **string** dark or light value




