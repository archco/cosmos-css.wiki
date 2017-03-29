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
  - selector: {String} selector for querySelectorAll().
  - type: {String} event type.
  - listener: {Function} event listener.
  - useCapture: {boolean} (optional) default=false. 

- Return: {Number|null} number of effected elements or null.

### findAncestor
- Syntax
```javascript
Util.findAncestor(element, selector);
```
- Parameters
  - element: {Element} current element.
  - selector: {String} selector string.
- Return: {Element|null}

### wrap
Wrap each match elements by div.wrapper.
- Syntax
```javascript
Util.wrap(target, wrapper);
```
- Parameters
  - target: {String} target's query selector.
  - wrapper: {String} wrapper's class name. (e.g. 'wrapper' -> `<div class="wrapper">`
- Return: {void}

### wrapAll
Wrapping all matched elements inside to div.wrapper.
- Syntax
```javascript
Util.wrapAll(target, wrapper);
```
- Parameters
  - target: {String} target's query selector.
  - wrapper: {String} wrapper's class name. (e.g. 'wrapper' -> `<div class="wrapper">`
- Return: {void}

### locationSearchToObject
location.search to Object.
- Syntax
```javascript
Util.locationSearchToObject();
```

- Return: {Object|null}

### searchToObject
> [HTMLAnchorElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAnchorElement)  
Convert HTMLAnchorElement.search to object.
- Syntax
```javascript
Util.searchToObject(search);
```
- Parameter
  - search: {String} value of HTMLAnchorElement.search
- Return: {Object|null}

### isContains
Returns true if "big object" contains "small object".
- Syntax
```javascript
Util.isContains(big, small);
```
- Parameter
  - big: {mix}
  - small: {mix}
- Return: {Boolean}