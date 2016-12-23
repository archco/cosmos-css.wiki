## Summary
> [sass/components/scaffolding](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_scaffolding.scss)

## Tags Default Setting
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

## Scaffolding Tags with Optional Class
### `.pad`
* article with `.pad`
```html
  <article class="pad">...</article>
```
* section with `.pad`
```html
  <section class="pad">...</section>
```
### `.accent`
* heading with `.accent`
```html
  <h1 class="accent">...</h1>
```
