##Summary
> [sass/components/button](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_button.scss)

###Option Keywords
- [color-set](https://github.com/archco/cosmos-css/wiki/color-set): `info` `success` `warning` `danger` `primary` `secondary`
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

## Notes
### Button text color
> [issue #70](https://github.com/archco/cosmos-css/issues/70)  
[variable.scss](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/_variable.scss#L103)

```sass
// If this set false, button color will be contrast color based by background color.
$button-color-is-enable: false; 
```
