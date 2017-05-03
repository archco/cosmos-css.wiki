## Summary
> [js/lib/utils/element-util](https://github.com/archco/cosmos-css/blob/master/src/js/lib/utils/element-util.js)

The utility library for DOM Elements.
## Usage
```javascript
import { Util } from 'cosmos-css';
const ElementUtil = Util.ElementUtil;

ElementUtil.addClass('#target', 'success');
```
### Functions
- [Element Functions](#element-functions)
- [Class Functions](#class-functions)
- [Display Functions](#display-functions)
- [Filter Functions](#filter-functions)
- [Sort Functions](#sort-functions)

## Element Functions
### getElement
- Syntax
```javascript
let element = ElementUtil.getElement(selector, base = document);
```
- Param  {String|Element|NodeList} selector
- Param  {Element} [ base = document ]
- Return {Element}

### getElements
- Syntax
```javascript
let nodes = ElementUtil.getElements(selector, base = document);
```
- Param  {String|Element|NodeList} selector
- Param  {Element} [ base = document ]
- Return {NodeList}

### addClass
- Syntax
```javascript
ElementUtil.addClass(selector, className);
```
- Param  {String} selector
- Param  {String} className
- Return {void}

### removeClass
- Syntax
```javascript
ElementUtil.removeClass(selector, className);
```
- Param {String} selector
- Param {String} className
- Return {void}

### toggleClass
- Syntax
```javascript
ElementUtil.toggleClass(selector, className);
```
- Param {String} selector
- Param {String} className
- Return {void}
