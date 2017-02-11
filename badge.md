## Summary
> [sass/components/badge](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_badge.scss)

## Usage
### Default Badge
```html
<h1>Heading <span class="badge">New</span></h1>
```
### Badge with Color-set
> [Color-set](https://github.com/archco/cosmos-css/wiki/color-set)

Available color keywords: primary, secondary, info, success, warning, danger, error
```html
<p>text and badge <span class="badge primary">Primary</span></p>
```

### Use badge as link
```html
<p>text and badge <a class="badge success" href="#">Link</a></p>
```

### Rounded Badge
```html
<a href="#">New Blog <span class="badge rounded success">4</span></a>
```

### Icon Badge
```html
<p>
  text and 
  <span class="badge icon info">
    <i class="fa fa-bell-o" aria-hidden="true"></i>
  </span>
</p>
```