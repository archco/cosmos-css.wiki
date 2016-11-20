##Summary
sass > components > card

###Option Keywords
- size: `small` `large` (default: medium)
- direction: `horizontal` (default: vertical)
- display: `inline` (default: block)
- hover: `hoverable`

##Usage
###Vertical Card (default)
```
<div class="card">
  <div class="card-image">
    <img src="card-image.jpg">
  </div>
  <div class="card-content">
    <span>Card content</span>
  </div>
</div>
```
###Horizontal Card
```
<div class="card horizontal large">
  <div class="card-image">
    <img src="image.jpg">
  </div>
  <div class="card-content">
    <span>Card content</span>
  </div>
</div>
```
###Inline
```
<div class="card inline small">
  <div class="card-image">
    <img src="image.jpg">
  </div>
  <div class="card-content">
    <span>Card content</span>
  </div>
</div>
```
###Hoverable
```
<a href="#" class="card small hoverable">
  <div class="card-image">
    <img src="image.jpg">
  </div>
  <div class="card-content">
    <span>Card content</span>
  </div>
</a>
```