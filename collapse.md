## Summary
> [js/modules/collapse](https://github.com/archco/cosmos-css/blob/master/src/js/modules/collapse.js)  
[scss/components/collapse](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_collapse.scss)

## Usage
### Collapse
* html structure
```html
<div class="collapse-toggle" data-target="#panel1">Panel One</div>
<div class="collapse-panel" id="panel1">
  <p>...</p>
</div>
```
* Preselected
```html
<div class="collapse-toggle active" data-target="#panel1">...</div>
```
### Accordion
* html structure
```html
<ul class="accordion">
  <li>
    <div class="accordion-head">List item 1</div>
    <div class="accordion-body">
      <p>...</p>
    </div>
  </li>
  <li>
    <div class="accordion-head">List item 1</div>
    <div class="accordion-body">
      <p>...</p>
    </div>
  </li>
</ul>
```
* Preselected
```html
  <div class="accordion-head active">...</div>
```

### Collapse with icon
Available class: `with-plus`, `with-caret` and `with-arrow`
```html
<!-- collapse with icon -->
<div class="collapse-toggle with-plus" data-target="#panel1">Panel One</div>

<!-- accordion with icon -->
<ul class="accordion">
  <li>
    <div class="accordion-head with-caret">List item 1</div>
    <div class="accordion-body">
    ...  
    </div>
  </li>
  ...
</ul>
```