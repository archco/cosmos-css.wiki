## Summary
> [scss/components/chip](https://github.com/archco/cosmos-css/blob/master/src/scss/components/_chip.scss)  
[js/modules/chip](https://github.com/archco/cosmos-css/blob/master/src/js/modules/chip.js)

- chip.scss: Display simple information in inline-block form. It is often used for tags and contacts.
- [chip.js](#chip-js): This functional module provides convenience for adding or deleting chips in the container.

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

## Chip-JS
### constructor
- Syntax
```javascript
var chip = new Chip(container[, option ={}]);
```
- Parameters
  - container: {String} query string.
  - option: {Object}
  ```javascript
  {
    tag: 'span', // chip's tagName. span, div, a ...
    close_button: true, // enable close button.
    close_action: 'remove' // close action. remove | hide
  }
  ```
### add
- Syntax
```javascript
chip.add(text[, imgSrc = '', data = {}]);
```
- Parameters
  - text: {String} chip's textContent.
  - imgSrc: {String} if exist, img tag append into chip.
  - data: {Object} dataset values.
- Return: {void}
- Example
  ```javascript
  // if chip's tagName is 'A',
  let data = {
    href: '/goto/link-page',
    id: 1,
    slug: 'link-page'
  };
  chip.add('link','',data);
  ```
  This chip become to following tags.
  ```html
  <a class="chip" href="/goto/link-page" data-id="1" data-slug="link-page">
    link
  </a>
  ```
### removeAll
- Syntax
```javascript
chip.removeAll();
```
- Return: {Number} count of removed chips.