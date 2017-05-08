## Summary
> [js/lib/color.js](https://github.com/archco/cosmos-css/blob/master/src/js/lib/color.js)

javascript color utilities.

### Usage
```javascript
import Cosmos from 'cosmos-css';
let lightness = Cosmos.lib.Color.lightness('#dde4e9');
// --- or ---
import { Color } from 'cosmos-css';
let value = Color.contrast('#28a745');
```

## Static Methods
### hexToRgb
Hex color convert to RGB array.
- Syntax
```javascript
let rgbArray = Color.hexToRgb(hex);
```
- Param {String} hex - hex value of color.
- Return {Array} (e.g. [255, 255, 255])

### rgbToHex
RGB values convert to hex color string.
- Syntax
```javascript
let hexColor = Color.rgbToHex(r, g, b, toShort = false);
```
- Param {Number} r - red value (0~255)
- Param {Number} g - green value (0~255)
- Param {Number} b - blue value (0~255)
- Param {Boolean} [ toShort = false ] if true, convert to shorthand.
- Return {String} (e.g. "#ffffff" or "#fff")

### lightness
get RGB color's lightness value.
> Reference links  
https://www.w3.org/TR/AERT#color-contrast  
https://en.wikipedia.org/wiki/HSL_and_HSV#Lightness

- Syntax
```javascript
let value = Color.lightness(color);
```
- Param {String|Array} color
- Return {Number} (0 ~ 255)

### contrast
return contrast color
> If use contrast method in scss, use function `getContrast($color, $dark, $light)`
[source](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_color-set.scss#L36)

- Syntax
```javascript
let color = Color.contrast(color, dark = '#000', light = '#fff');
```
- Param {String|Array} color
- Param {String} [ dark = '#000' ]
- Param {String} [ light = '#fff' ]
- Return {String} - dark or light color.




