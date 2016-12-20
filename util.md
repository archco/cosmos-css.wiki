## Summary
js > lib > util  
cosmos-css javascript utilities.

## Functions
### Util.eventOnSelector()
The helper function that if exists selected elements by querySelectorAll(), adds event listener each one.

- Syntax
```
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

### Util.findAncestor()
- Syntax
```
Util.findAncestor(element, selector);
```
- Parameters
  - element: Element, current element.
  - selector: string, selector string.
- Return
  - element