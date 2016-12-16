##Summary
js > cosmos-modules > dropdown

##Usage
### Hover Dropdown
```
<div class="dropdown">
  <button class="dropdown-btn btn">Hover</button>
  <ul class="dropdown-content">
    <li><a href="#">hello</a></li>
    <li><a href="#">drop</a></li>
    <li><a href="#">down</a></li>
  </ul>
</div>
```
### Toggle Dropdown
```
<div class="dropdown">
  <button class="dropdown-toggle btn">Toggle</button>
  <ul class="dropdown-content">
    <li><a href="#">hello</a></li>
    <li><a href="#">drop</a></li>
    <li><a href="#">down</a></li>
  </ul>
</div>
```
### Content Align
- ~~Center (default)~~ [read issue](https://github.com/archco/cosmos-css/issues/63)
- Left (default)
  ```
    <ul class="dropdown-content" data-align="left">
  ```
- Right
  ```
    <ul class="dropdown-content" data-align="right">
  ```

##Etc