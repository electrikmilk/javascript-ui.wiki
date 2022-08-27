You can define a view in one Javascript file, and load it into another where you pass it into `view()`.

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


Resulting HTML:

```html
<section>
    <p style="color: green;">Hello, World!</p>
</section>
```

Result in browser:

![Example](https://i.imgur.com/8MgKcE4.png)