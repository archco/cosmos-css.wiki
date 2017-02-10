## Summary
A module that helps you to easily work with CRUD within a single page.
> [js/modules/simple-crud](https://github.com/archco/cosmos-css/blob/master/src/cosmos/js/modules/simple-crud.js)  
[sass/components/simple-crud](https://github.com/archco/cosmos-css/blob/master/src/cosmos/sass/components/_simple-crud.scss)

## Usage
html structure
```html
<ul class="simple-crud-list">
  <li class="simple-crud-item">
    <div class="simple-crud-view-read show">
      <!-- read view -->
      <span>Item data</span>
      <span class="simple-crud-actions">
        <button class="simple-crud-update btn">Edit</button>
        <button class="simple-crud-delete btn danger">Delete</button>
      </span>
    </div>
    <div class="simple-crud-view-update">
      <!-- update view -->
      <form class="form-inline" action="#" method="POST">
        <!-- Edit form -->
        <span class="simple-crud-actions">
          <button class="simple-crud-cancel btn" type="button">Cancel</button>
          <button class="btn success" type="submit">Edit</button>
        </span>
      </form>
    </div>
    <div class="simple-crud-view-delete">
      <!-- delete view -->
      <span class="color-danger">
        <b>Are you sure?</b> Remove this model?
      </span>
      <span class="simple-crud-actions">
        <form class="form-inline" action="#" method="POST">
          <button class="btn danger" type="submit">Delete</button>
          <button class="simple-crud-cancel btn" type="button">Cancel</button>
        </form>
      </span>
    </div>
  </li>
</ul>
```