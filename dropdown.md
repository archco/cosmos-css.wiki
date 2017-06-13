## Summary
> [js/modules/dropdown](https://github.com/archco/cosmos-css/blob/master/src/js/modules/dropdown.js)  
[scss/components/dropdown](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_dropdown.scss)

## Usage
### Hover Dropdown
```html
<div class="dropdown">
  <button class="dropdown-btn btn">Hover</button>
  <div class="dropdown-content">
    <a href="#" class="dropdown-item">Link 1</a>
    <a href="#" class="dropdown-item">Link 2</a>
    <a href="#" class="dropdown-item">Link 3</a>
  </div>
</div>
```
### Toggle Dropdown
```html
<div class="dropdown">
  <button class="dropdown-toggle btn">Dropdown</button>
  <div class="dropdown-content">
    <a href="#" class="dropdown-item">Link 1</a>
    <a href="#" class="dropdown-item">Link 2</a>
    <a href="#" class="dropdown-item">Link 3</a>
  </div>
</div>
```
### Alignment of dropdown content
- Left (default)
  ```html
  <div class="dropdown-content" data-align="left">
  ```
- Center (It is not works in IE11 - [issue #63](https://github.com/archco/cosmos-css/issues/63))
  ```html
  <div class="dropdown-content" data-align="center">
  ```
- Right
  ```html
  <div class="dropdown-content" data-align="right">
  ```