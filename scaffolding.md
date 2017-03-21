## Summary
> [scss/components/scaffolding](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_scaffolding.scss)

- [Tags Default](#tags-default)
- [Optional Class](#optional-class)


## Tags Default
### Link
> Issue [#44](https://github.com/archco/cosmos-css/issues/44)

The default link causes an underline when hovering. Do one of the following to write <a> to avoid underlining.
- Add class `.no-deco` e.g. `<a href="#" class="no-deco">`
- In scss, use placeholder `%link-no-deco`

  ```scss
  .target {
    @extend %link-no-deco;
  }
  ```
- In scss, use mixin `no-decoration()`
  ```scss
  .target {
    @include no-decoration;
  }
  ```

### Table
#### Basic and Center position
```html
<table class="table center">
  <thead>...</thead>
  <tbody>...</tbody>
</table>
```
#### Bordered
```html
  <table class="table bordered">...</table>
```
#### Striped
```html
  <table class="table striped">...</table>
```
#### Hover
```html
  <table class="table hover">...</table>
```
#### Responsive
* triggered by classname
```html
  <table class="table responsive">...</table>
```
* wrapper around
```html
<div class="table-responsive-wrapper">
  <table>...</table>
</div>
```

## Optional Class
### pad
* article with `.pad`
```html
  <article class="pad">...</article>
```
* section with `.pad`
```html
  <section class="pad">...</section>
```
### accent
* heading with `.accent`
```html
  <h1 class="accent">...</h1>
```

### list
- `.list`
```html
<ul class="list">
  <li>item 1</li>
  <li>item 2</li>
  <li>item 3</li>
</ul>
```
- `.list-group`
```html
<ul class="list-group">
  <li>item 1</li>
  <li>item 2</li>
  <li>item 3</li>
</ul>
```
- `.list-horizontal`
```html
<ul class="list-horizontal">
  <li>item 1</li>
  <li>item 2</li>
  <li>item 3</li>
</ul>
```