You can define a view in one Javascript file, and load it into another where you pass it into `view()`.

## Entire views

`view.js`:
```javascript
import {Section} from 'jsUI';
import {Text} from 'jsUI';

export default [
	Section([
		Text("Hello, World!")
			.textColor("green")
	])
]
```

`index.js`:
```javascript
import * as jsUI from 'jsUI';
import * as loadedView from './view.js'

window.onload = () => {
	jsUI.view(loadedView)
};
```

## With other components

`header.js`:
```javascript
import {Header,Text} from 'jsUI';

export default [
	Header([
		Image('logo.png')
	])
]
```

`index.js`:
```javascript
import * as jsUI from 'jsUI';
import * as Nav from './view.js'

window.onload = () => {
    jsUI.view([
        Nav,
        Section([
            // ..
        ])
    ])
};
```