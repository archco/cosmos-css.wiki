## Summary
> [js/modules/toast](https://github.com/archco/cosmos-css/blob/master/src/js/modules/toast.js)

## Usage
```javascript
import { Toast } from 'cosmos-css';
Toast.makeText('Hello World!', 3000).show();
// --- or ---
import Cosmos from 'cosmos-css';
Cosmos.Toast.makeText('Hello World!', 3000).show();
```
### makeText
static method. make Toast instance.
- Syntax
```javascript
let toast = Toast.makeText(text, duration = 3000, option = {});
```
- Param {String} text
- Param {Number} [ duration = 3000 ] - The duration of text showing. (ms)
- Param {Object} [ option = {} ] - [toast-option](#toast-option)
- Return {Toast} - instance of Toast.

### show
public method. Display Toast.
- Syntax
```javascript
toast.show();
```
- Return {void}

### toast-option
```javascript
let toastOption = {
  log_enable: true, // Enable console.log() when toast.show().
  close_type: 'remove', // 'hide' or 'remove'
};
```