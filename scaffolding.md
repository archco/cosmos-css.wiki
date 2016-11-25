## Summary
> sass > components > scaffolding

tags default setting

## Link
> Issue [#44](https://github.com/archco/cosmos-css/issues/44)

The default link causes an underline when hovering. Do one of the following to write <a> to avoid underlining.
- Add class `.no-deco` e.g. `<a href="#" class="no-deco">`
- In scss, use placeholder `%link-no-deco`

  ```
  .target {
    @extend %link-no-deco;
  }
  ```
- In scss, use mixin `no-decoration()`
  ```
  .target {
    @include no-decoration;
  }
  ```
