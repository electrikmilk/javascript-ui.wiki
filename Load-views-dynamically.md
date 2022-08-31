You can define a view in one Javascript file, and load it into another where you pass it into `view()`.

## Entire views

`view.js`:
```javascript
import {Section,Text} from 'javascript-ui';

export default [
	Section([
		Text("Hello, World!")
			.textColor("green")
	])
]
```

`index.js`:
```javascript
import * as jsUI from 'javascript-ui';
import * as loadedView from './view.js'

window.onload = () => {
	jsUI.view(loadedView)
};
```

## With other components

`nav.js`:
```javascript
import {Header,Text} from 'javascript-ui';

export default [
	Header([
		Image('logo.png')
	])
]
```

`index.js`:
```javascript
import * as jsUI from 'javascript-ui';
import * as Nav from './nav.js'

window.onload = () => {
    jsUI.view([
        Nav,
        Section([
            // ..
        ])
    ])
};
```