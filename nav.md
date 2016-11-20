##Summary
js > cosmos-modules > nav

###Option Keywords
- `nav-header`
  - `nav-brand` `nav-brand text`
  - `menu-toggle`
- `menu-wrapper`
  - `menu-left` `menu-right`
  - `menu-center`
- menu item
  - `hide-only-mobile` `active`

##Usage
###Left and Right Menu (float)
```
<nav>
  <div class="nav-header">
    <a class="nav-brand text" href="test.html">Brand Logo</a>
    <button class="menu-toggle" type="button">
      <span class="hide">Toggle Navigation</span>
      <div class="icon-bar1"></div>
      <div class="icon-bar2"></div>
      <div class="icon-bar3"></div>
    </button>
  </div>
  <div class="menu-wrapper">
    <ul class="menu-left">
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
    <ul class="menu-right">
      <li><a href="#">Login</a></li>
      <li><a href="#">Register</a></li>
    </ul>
  </div>
</nav>
```
###Menu-center
```
<nav>
  <div class="nav-header">
    <a class="nav-brand text" href="test.html">Brand Logo</a>
    <button class="menu-toggle" type="button">
      <span class="hide">Toggle Navigation</span>
      <div class="icon-bar1"></div>
      <div class="icon-bar2"></div>
      <div class="icon-bar3"></div>
    </button>
  </div>
  <div class="menu-wrapper">
    <ul class="menu-center">
      <li class="hide-only-mobile"><a href="#">Home</a></li>
      <li class="active"><a href="#">active</a></li>
      <li><a href="#">link</a></li>
    </ul>
  </div>
</nav>
```