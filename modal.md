## Summary
js > modules > modal

## Usage
### on HTML
```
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
```
<script>
  Modal.dialog("Hello, World!");
</script>
```
