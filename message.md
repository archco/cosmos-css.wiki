##Summary
js > cosmos-modules > message
###Usable Colors
- info
- success
- warning
- error

##Usage
###html
```
<div class="message-box success">
  <span>This is message box.</span>
  <button class="btn-close-message"><i class="fa fa-times" aria-hidden="true"></i></button>
</div>
```
###script
`<div id="message-container"></div>`
```
<script>
  showMessage('Error message', 'error');
</script>
```