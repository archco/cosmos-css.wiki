## Summary
> [scss/components/message](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_message.scss)  
[js/modules/message](https://github.com/archco/cosmos-css/blob/master/src/js/modules/message.js)

> based on [Color-set](https://github.com/archco/cosmos-css/wiki/color-set)

Available color keywords: default, primary, secondary, info, success, warning, danger, error, light, dark, shade, link

## Usage
### HTML
```html
<div class="message-box success">
  <span>This is message box.</span>
  <button class="btn-close at-right-middle"><i class="fa fa-times" aria-hidden="true"></i></button>
</div>
```
### Use Script
in html
```html
<div id="message-container"></div>
```
in script
```javascript
showMessage('Error message', 'error');
```