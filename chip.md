## Summary
> [scss/components/chip](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_chip.scss)  
[js/modules/chip](https://github.com/archco/cosmos-css/blob/master/src/js/modules/chip.js)

- chip.scss: Display simple information in inline-block form. It is often used for tags and contacts.
- chip.js: This functional module provides convenience for adding or deleting chips in the container.

## Usage
- Use by only tag
```html
<!-- when use chip as tag. -->
<span class="chip">TagSample</span>
<span class="chip">TagSample
  <button class="btn-close removeable">✖</button>
</span>

<!-- when use chip as contact. -->
<span class="chip">
  <img src="avatar.png" alt="contact image">
  John Doe
  <button class="btn-close hideable">✖</button>
</span>

<!-- link -->
<a class="chip" href="#">
  <img src="avatar.png" alt="contact image">
  John Doe
</a>
```

- with script
```html
<!-- html -->
<div id="tag-container"></div>
```
```javascript
import { Chip } from 'cosmos-css';

var chip = new Chip('#tag-container');
chip.add('newTag');
```