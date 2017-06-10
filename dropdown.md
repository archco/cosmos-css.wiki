## Summary
> [js/modules/dropdown](https://github.com/archco/cosmos-css/blob/master/src/js/modules/dropdown.js)  
[scss/components/dropdown](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_dropdown.scss)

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
### Alignment of dropdown content
- Left (default)
  ```html
  <ul class="dropdown-content" data-align="left">
  ```
- Center (It is not works in IE11 - [issue #63](https://github.com/archco/cosmos-css/issues/63))
  ```html
  <ul class="dropdown-content" data-align="center">
  ```
- Right
  ```html
  <ul class="dropdown-content" data-align="right">
  ```