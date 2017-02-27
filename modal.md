## Summary
> [js/modules/modal](https://github.com/archco/cosmos-css/blob/master/src/js/modules/modal.js)  
[scss/components/modal](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_modal.scss)

## Usage
### on HTML
```html
<!-- modal trigger button -->
<button class="btn" data-toggle="modal" data-target="#modal1">Open Modal</button>

<!-- modal -->
<div class="modal" id="modal1">
  <div class="modal-content">
    <h4>Modal Test</h4>
    <p>modal contents</p>
  </div>
</div>
```
### on JS
```javascript
<script>
  Modal.dialog("Hello, World!");
</script>
```
