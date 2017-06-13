## Summary
> [scss/components/button](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_button.scss)

- [Usage](#usage)
- [Notes](#notes)
- [btn-close](https://github.com/archco/cosmos-css/wiki/button-js)

### Option Keywords
- based on [Color-set](https://github.com/archco/cosmos-css/wiki/color-set)  
  Available color keywords: default, primary, secondary, info, success, warning, danger, error, light, dark, shade, link
- style: `full-width`
- disabled: `disabled`

## Usage
### btn
```html
  <button class="btn danger">Danger</button>
  <a class="btn info" href="#">link button</a>
```
### btn-flat
```html
  <button class="btn-flat success">Success</button>
  <a class="btn-flat warning" href="#">link button</a>
```
### btn-icon
```html
  <button class="btn-icon warning">
    <i class="fa fa-exclamation" aria-hidden="true"></i>
  </button>
```
### disabled
```html
  <button class="btn" disabled>Button</button>
```

### Button is loading
This uses [loader](https://github.com/archco/cosmos-css/wiki/loader)
```html
<button class="btn is-loading">loading</button>
```

### Button Group
#### Horizontal button group (default)
```html
<div class="btn-group">
  <button class="btn">Left</button>
  <button class="btn">Center</button>
  <button class="btn">Right</button>
</div>
```

#### Vertical button group
```html
<div class="btn-group-vertical">
  <button class="btn">Top</button>
  <button class="btn">Middle</button>
  <button class="btn">Bottom</button>
</div>
```

#### Available content buttons
- `.btn`, `.btn-flat`, `.dropdown`
```html
<div class="btn-group">
  <div class="dropdown">
    <button class="dropdown-btn">hover dropdown</button>
    <div class="dropdown-content">
      <a href="#" class="dropdown-item">Link 1</a>
      <a href="#" class="dropdown-item">Link 2</a>
      <a href="#" class="dropdown-item">Link 3</a>
    </div>
  </div>
  <button class="btn-flat">btn-flat</button>
  <div class="dropdown">
    <button class="dropdown-toggle">toggle dropdown</button>
    <div class="dropdown-content">
      <a href="#" class="dropdown-item">Link 1</a>
      <a href="#" class="dropdown-item">Link 2</a>
      <a href="#" class="dropdown-item">Link 3</a>
    </div>
  </div>
  <button class="btn">btn</button>
</div>
```

## Notes
### Button text color
> [issue #70](https://github.com/archco/cosmos-css/issues/70)  
[variable.scss](https://github.com/archco/cosmos-css/blob/master/src/scss/_variable.scss#L135)

```sass
// If this set false, button color will be contrast color based by background color.
$button-color-is-enable: false; 
```

