## Summary
> [js/modules/nav](https://github.com/archco/cosmos-css/blob/master/src/js/modules/nav.js)  
[scss/components/nav](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_nav.scss)  


## Usage
### Default
```html
<nav class="navbar">
  <div class="navbar-header">
    <a href="#" class="navbar-brand">Navbar</a>
    <button class="navbar-toggle">Toggle Navigation</button>
  </div>

  <div class="navbar-body">
    <ul class="navbar-nav">
      <li class="nav-item"><a href="#" class="nav-link">link1</a></li>
      <li class="nav-item active"><a href="#" class="nav-link">link2</a></li>
      <li class="nav-item"><a href="#" class="nav-link">link3</a></li>
    </ul>
  </div>
</nav>
```

### Menu justify with flexbox helper class
```html
<div class="navbar-body justify-content-between">
  <!-- left menu -->
  <ul class="navbar-nav">
    <li class="nav-item"><a href="#" class="nav-link">left1</a></li>
    <li class="nav-item active"><a href="#" class="nav-link">left2</a></li>
    <li class="nav-item"><a href="#" class="nav-link">left3</a></li>
  </ul>
  <!-- right menu -->
  <ul class="navbar-nav">
    <li class="nav-item"><a href="#" class="nav-link">right</a></li>
    <li class="nav-item">
      <div class="dropdown">
        <button class="dropdown-toggle btn">Dropdown</button>
        <div class="dropdown-content">
          <a href="#" class="dropdown-item">Link 1</a>
          <a href="#" class="dropdown-item">Link 2</a>
          <a href="#" class="dropdown-item">Link 3</a>
        </div>
      </div>
    </li>
  </ul>
</div>
```

### Nav Position
It used [helper#position](https://github.com/archco/cosmos-css/wiki/helper#position).
```html
<!-- fixed top nav -->
<nav class="navbar fixed-top">...</nav>

<!-- sticky top nav -->
<nav class="navbar sticky-top">...</nav>
```
**Note**: `.sticky-top` isn't supported in IE and Edge. it will be as static(initial value).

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