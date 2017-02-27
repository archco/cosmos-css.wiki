## Summary
> [js/lib/util](https://github.com/archco/cosmos-css/blob/master/src/js/lib/util.js)

The javascript utilities.

### Usage
* If want import as library in webpack modules.
```javascript
import { Util } from 'cosmos-css';

Util.wrap('div.target', 'wrapper');
```
* If want call it via window.Comos object.
```javascript
// In your app.js (webpack entry file)
import Cosmos from 'cosmos-css';
window.Cosmos = Cosmos;
...
// and call Util
let parent = Cosmos.Util.findAncestor(element, 'div.parent');
```

## Functions
### eventOnSelector
The helper function that if exists selected elements by querySelectorAll(), adds event listener each one.

- Syntax
```javascript
Util.eventOnSelector(selector, type, listener[, useCapture]);
```

- Parameters
  - selector: string, selector for querySelectorAll().
  - type: string, event type.
  - listener: function, event listener.
  - useCapture: boolean, (optional) default=false. 

- Return
  - If no exists selected elements: **null**
  - else if call addEventLister() was successfully: **number** (number of effected elements)

### findAncestor
- Syntax
```javascript
Util.findAncestor(element, selector);
```
- Parameters
  - element: Element, current element.
  - selector: string, selector string.
- Return
  - element

### wrap
Wrap each match elements by div.wrapper.
- Syntax
```javascript
Util.wrap(target, wrapper);
```
- Parameters
  - target: string, target's query selector.
  - wrapper: string, wrapper's class name. (e.g. 'wrapper' -> `<div class="wrapper">`
- Return
  - void

### wrapAll
Wrapping all matched elements inside to div.wrapper.
- Syntax
```javascript
Util.wrapAll(target, wrapper);
```
- Parameters
  - target: string, target's query selector.
  - wrapper: string, wrapper's class name. (e.g. 'wrapper' -> `<div class="wrapper">`
- Return
  - void