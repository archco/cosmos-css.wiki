## Summary
> [js/modules/simple-crud](https://github.com/archco/cosmos-css/blob/master/src/js/modules/simple-crud.js)  
[sass/components/simple-crud](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_simple-crud.scss)

A module that helps you to easily work with CRUD within a single page.

## Usage
### HTML Structure
```html
<ul class="simple-crud-list">
  <li class="simple-crud-item">
    <!-- read view -->
    <div class="simple-crud-view-read show">
      <span class="content">Item data</span>
      <span class="actions btn-group">
        <button class="simple-crud-update btn">Edit</button>
        <button class="simple-crud-delete btn danger">Delete</button>
      </span>
    </div>

    <!-- update view -->
    <form action="#" method="POST" class="form-inline simple-crud-view-update">
      <span class="content">
        <input type="text" name="name" value="old value">
        ...
      </span>
      <span class="actions btn-group">
        <button class="simple-crud-cancel btn">Cancel</button>
        <button type="submit" class="btn success">Edit</button>
      </span>
    </form>

    <!-- delete view -->
    <form action="#" method="POST" class="form-inline simple-crud-view-delete">
      <span class="content">
        <span class="color-danger"><b>Are you sure?</b> Remove this item?</span>
      </span>
      <span class="actions btn-group">
        <button type="submit" class="btn danger">Delete</button>
        <button class="simple-crud-cancel btn">Cancel</button>
      </span>
    </form>
  </li>
  ...
</ul>
```