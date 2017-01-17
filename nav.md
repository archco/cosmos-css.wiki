##Summary
> [sass/components/nav](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_nav.scss)  
[js/modules/nav](https://github.com/archco/cosmos-css/blob/master/src/cosmos/js/modules/nav.js)

### Option Keywords
- `nav-header`
  - `nav-brand` `nav-brand text`
  - `menu-toggle`
- menu align
  - `.menu-left` `.menu-right` `.menu-center` `.menu-between` `.menu-around`
- `menu-float-wrapper`
  - `menu-float-left` `menu-float-right`
- menu item
  - `hide-only-mobile` `active`

## Usage
### Menu align with flexbox
* available align: `menu-left`, `menu-right`, `menu-center`, `menu-between`, `menu-around`
```html
<nav class="navbar">
  <div class="nav-header">
    <a class="nav-brand text" href="test.html">Brand Logo</a>
    <button class="menu-toggle" type="button">
      <span class="hide">Toggle Navigation</span>
      <div class="icon-bar1"></div>
      <div class="icon-bar2"></div>
      <div class="icon-bar3"></div>
    </button>
  </div>
  <ul class="menu-center">
    <li class="hide-only-mobile"><a href="#">Home</a></li>
    <li class="active"><a href="#">active</a></li>
    <li><a href="#">link</a></li>
  </ul>
</nav>
```
### Left and Right Menu (float)
```html
<nav class="navbar">
  <div class="nav-header">
    <a class="nav-brand text" href="test.html">Brand Logo</a>
    <button class="menu-toggle" type="button">
      <span class="hide">Toggle Navigation</span>
      <div class="icon-bar1"></div>
      <div class="icon-bar2"></div>
      <div class="icon-bar3"></div>
    </button>
  </div>
  <div class="menu-float-wrapper">
    <ul class="menu-float-left">
      <li class="hide-only-mobile"><a href="#">Home</a></li>
      <li class="active"><a href="#">active</a></li>
      <li><a href="#">link</a></li>
      <li class="dropdown">
        <button class="dropdown-toggle">dropdown <i class="fa fa-caret-down" aria-hidden="true"></i></button>
        <ul class="dropdown-content">
          <li><a href="#">link1</a></li>
          <li><a href="#">link2</a></li>
          <li><a href="#">link3</a></li>
        </ul>
      </li>
    </ul>
    <ul class="menu-float-right">
      <li><a href="#">Login</a></li>
      <li><a href="#">Register</a></li>
    </ul>
  </div>
</nav>
```

### Activator (Beta version)
* read detail [issue #83](https://github.com/archco/cosmos-css/issues/83)
* usage
```html
  <nav class="navbar">
    <ul class="menu-center use-activator">
      ...
    </ul>
  </nav>
```