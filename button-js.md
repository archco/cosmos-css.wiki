## Summary
> [js/modules/button.js](https://github.com/archco/cosmos-css/blob/master/src/js/modules/button.js)

The helper module for element or layout with close button. This module used in message.js, modal.js, and chip.js.

## Keywords
### Tag class names
- close button: `.btn-close`
- close button position: `.at-corner` `.at-right-middle`
- close button action: `removeable` `hideable`

## Usage
- Use by only tag
```html
<!-- in html -->
<span>test text<button class="btn-close hideable">✖</button>
<div class="pad bg-color-secondary" style="position:relative;">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit</p>
  <button class="btn-close at-corner removeable">✖</button>
</div>
```

- Use by script
```javascript
// in javascript
import { Button } from 'cosmos-css';

var target = document.querySelector('#target');
Button.addBtnClose(panel, {
  close_position: 'corner',
  close_style: 'icon'
}, function (event) {
  // click event handler
});
```

## Methods
### addBtnClose
- syntax
```javascript
Button.addBtnClose(element, option = {}, callback = null);
```
- parameters
  - element: Element, target element.
  - option: Object, options.
  - callback: function, click event handler.
- return: void
- Options
```javascript
{
  close_enable: true,
  close_action: 'remove', // remove | hide
  close_position: 'default', // default | corner | right_middle
  close_style: 'default', // default | icon
  close_content: {
    default: '✖',
    icon: `<i class="fa fa-times" aria-hidden="true"></i>`
  }
}
```