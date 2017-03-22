## Summary
> [scss/components/button](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_button.scss)

- [Usage](#usage)
- [Notes](#notes)
- [btn-close](#btn-close)

### Option Keywords
- [color-set](https://github.com/archco/cosmos-css/wiki/color-set): primary, secondary, info, success, warning, danger, error
- style: `full-width`
- disabled: `disabled`

## Usage
### btn
```html
  <button class="btn danger">Danger</button>
  <a class="btn info" href="#">link button</a>
```
### btn-flat
```html
  <button class="btn-flat success">Success</button>
  <a class="btn-flat warning" href="#">link button</a>
```
### btn-icon
```html
  <button class="btn-icon warning">
    <i class="fa fa-exclamation" aria-hidden="true"></i>
  </button>
```
### disabled
```html
  <button class="btn" disabled>Button</button>
```

## Notes
### Button text color
> [issue #70](https://github.com/archco/cosmos-css/issues/70)  
[variable.scss](https://github.com/archco/cosmos-css/blob/master/src/scss/_variable.scss#L135)

```sass
// If this set false, button color will be contrast color based by background color.
$button-color-is-enable: false; 
```

## btn-close
> [js/modules/button.js](https://github.com/archco/cosmos-css/blob/master/src/js/modules/button.js)

The helper module for element or layout with close button. This module used in message.js, modal.js, and more.
- Usage
```html
<!-- in html -->
<span>test text<button class="btn-close">✖</button>
<div class="pad bg-color-secondary" style="position:relative;">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit</p>
  <button class="btn-close at-corner">✖</button>
</div>
```
```javascript
// in javascript
import { Button } from 'cosmos-css';

var panel = document.querySelector('#panel');
Button.addBtnClose(panel, {
  close_position: 'corner',
  close_style: 'icon'
}, function (event) {
  // click event handler
});
```

- methods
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