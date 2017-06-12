## Summary
> [scss/components/color-set](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_color-set.scss)

## Color-set
Available color keywords: default, primary, secondary, info, success, warning, danger, error, light, dark, shade, link

```sass
$color-set: (
  default: $default-color, // It's half value of background-color and background-color-invert.
  primary: $primary-color,
  secondary: $secondary-color,
  info: $info-color,
  success: $success-color,
  warning: $warning-color,
  danger: $danger-color,
  error: $danger-color,
  light: $light-color,
  dark: $dark-color,
  shade: $shade-color,
  link: $link-color,
);
```

## Components of uses this color-set
* [Badge](https://github.com/archco/cosmos-css/wiki/badge)
* [Button](https://github.com/archco/cosmos-css/wiki/button)
* [Helper](https://github.com/archco/cosmos-css/wiki/helper#color) : color of text and background
* [Message](https://github.com/archco/cosmos-css/wiki/message) : color of message box
* [Tab](https://github.com/archco/cosmos-css/wiki/tab#tab-tip-color) : tab tip color