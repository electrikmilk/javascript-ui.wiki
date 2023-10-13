Create a file that exports an array of elements to create a component you can use in a main view.

`nav.js`:
```javascript
import {Header,Text} from 'javascript-ui';

export default [
    Header([
        Image('logo.png')
    ]),
];
```


`main.js`:
```javascript
import {view} from 'javascript-ui';
import * as Nav from './nav.js'

window.onload = () => {
    view([
        Nav,
        Section([
            // ..
        ]),
    ]),
};
```