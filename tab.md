## Summary
> [js/modules/tab](https://github.com/archco/cosmos-css/blob/master/src/js/modules/tab.js)  
[scss/components/tab](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_tab.scss)

## Usage
### Default
* in HTML
```html
<ul class="tab">
  <li><a href="#tab1" class="tab-link active">tab1</a></li>
  <li><a href="#tab2" class="tab-link">tab2</a></li>
  <li><a href="#tab3" class="tab-link">tab3</a></li>
</ul>
<div id="tab1" class="tab-content">...</div>
<div id="tab2" class="tab-content">...</div>
<div id="tab3" class="tab-content">...</div>
```
### Fade Effect
* in HTML
```html
<ul class="tab fade">
  ...
</ul>
```

### Setting a default tab
* in HTML
```html
<ul class="tab">
  <li><a href="#tab1" class="tab-link active">tab1</a></li>
  ...
</ul>
```
* in script
```javascript
var tab = new Tab();
tab.setDefault(0,0); // param1: linkIndex, param2: tabIndex
```

### Tab Tip Color
> based by [color-set](https://github.com/archco/cosmos-css/wiki/color-set)

Available color keywords: primary, secondary, info, success, warning, danger, error

```html
<ul class="tab">
  <li><a href="#tab1" class="tab-link primary active">tab1</a></li>
  <li><a href="#tab2" class="tab-link warning">tab1</a></li>
  ...
</ul>
```