## Summary
> [js/lib/util](https://github.com/archco/cosmos-css/blob/master/src/js/lib/util.js)

The javascript utilities.

### Usage
```javascript
import Cosmos from 'cosmos-css';
let isMobile = Cosmos.lib.Util.isMobileSize();
// --- or ---
import { Util } from 'cosmos-css';
let obj = Util.locationSearchToObject();
```

## Functions
### eventOnSelector
**will be deprecated.** use instead [ElementUtil.addListener()](https://github.com/archco/cosmos-css/wiki/element-util#addlistener)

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
**will be deprecated.** use instead [ElementUtil.findAncestor()](https://github.com/archco/cosmos-css/wiki/element-util#findancestor)

- Syntax
```javascript
Util.findAncestor(element, selector);
```
- Parameters
  - element: {Element} current element.
  - selector: {String} selector string.
- Return: {Element|null}

### wrap
**will be deprecated.** use instead [ElementUtil.wrap()](https://github.com/archco/cosmos-css/wiki/element-util#wrap)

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
**will be deprecated.** use instead [ElementUtil.wrapAll()](https://github.com/archco/cosmos-css/wiki/element-util#wrapall)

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
let obj = Util.locationSearchToObject();
```
- Return {Object|null}

### searchToObject
> [HTMLAnchorElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAnchorElement)  
Convert HTMLAnchorElement.search to object.
- Syntax
```javascript
let obj = Util.searchToObject(search);
```
- Param {String} search - value of HTMLAnchorElement.search
- Return {Object|null}

### isContains
Returns true if "big object" contains "small object".
- Syntax
```javascript
let bool = Util.isContains(big, small);
```
- Param {mixed} big
- Param {mixed} small
- Return: {Boolean}

### isMobileSize
- Syntax
```javascript
let bool = Util.isMobileSize(size = 800);
```
- Param {Number} [ size = 800 ] - width (px)
- Return {Boolean}