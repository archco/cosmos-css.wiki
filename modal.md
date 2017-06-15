## Summary
> [js/modules/modal](https://github.com/archco/cosmos-css/blob/master/src/js/modules/modal.js)  
[scss/components/modal](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_modal.scss)

## Usage
### HTML Structure
```html
<!-- modal trigger -->
<button class="btn" data-trigger="modal" data-target="#modal1">Open Modal</button>
<a href="#modal1" data-trigger="modal">Open Modal</a>

<!-- modal content -->
<div id="modal1" class="modal">
  <div class="modal-content">

    <div class="modal-header">
      <h3>Modal Title</h3>
    </div>

    <div class="modal-body">
      <!-- content.. -->
    </div>

    <div class="modal-footer">
      <button class="btn default" data-trigger="modal-close">Cancel</button>
      <button class="btn success">OK</button>
    </div>

  </div>
</div>
```

### Simple text dialog in javascript
```javascript
Cosmos.Modal.dialog('text', 'title');
```
