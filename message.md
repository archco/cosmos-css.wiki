## Summary
> [sass/components/message](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_message.scss)  
[js/modules/message](https://github.com/archco/cosmos-css/blob/master/src/cosmos/js/modules/message.js)

Available color keywords (based by [color-set](https://github.com/archco/cosmos-css/wiki/color-set))

* primary
* secondary
* info
* success
* warning
* danger
* error (it's same as "danger")

## Usage
### HTML
```html
<div class="message-box success">
  <span>This is message box.</span>
  <button class="btn-close-message"><i class="fa fa-times" aria-hidden="true"></i></button>
</div>
```
### Use Script
in html
```html
  <div id="message-container"></div>
```
in script
```javascript
<script>
  showMessage('Error message', 'error');
</script>
```