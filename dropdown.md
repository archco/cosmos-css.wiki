## Summary
> [js/modules/dropdown](https://github.com/archco/cosmos-css/blob/master/src/cosmos/js/modules/dropdown.js)  
[sass/components/dropdown](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_dropdown.scss)

## Usage
### Hover Dropdown
```html
<div class="dropdown">
  <button class="dropdown-btn btn">Hover</button>
  <ul class="dropdown-content">
    <li><a href="#">hello</a></li>
    <li class="active"><a href="#">drop</a></li>
    <li><a href="#">down</a></li>
  </ul>
</div>
```
### Toggle Dropdown
```html
<div class="dropdown">
  <button class="dropdown-toggle btn">Toggle</button>
  <ul class="dropdown-content">
    <li><a href="#">hello</a></li>
    <li><a href="#">drop</a></li>
    <li class="active"><a href="#">down</a></li>
  </ul>
</div>
```
### Content Align
- ~~Center (default)~~ [read issue](https://github.com/archco/cosmos-css/issues/63)
- Left (default)
```html
  <ul class="dropdown-content" data-align="left">
```
- Right
```html
  <ul class="dropdown-content" data-align="right">
```