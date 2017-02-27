## Summary
> [scss/components/grid](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_grid.scss)

number of grid columns: 12

### Usable Column Keyword
- default (medium and up): `col-1`
- small: `col-sm-1`
- medium: `col-md-1`
- large: `col-lg-1`

## Usage
### default (medium and up)
```html
<div class="row">
  <div class="col-3">3/12 width</div>
  <div class="col-5">5/12 width</div>
  <div class="col-4">4/12 width</div>
</div>
```
### mixed
```html
<div class="row">
  <div class="col-lg-2 col-md-4 col-sm-6">responsive</div>
  <div class="col-lg-2 col-md-4 col-sm-6">responsive</div>
</div>
```


