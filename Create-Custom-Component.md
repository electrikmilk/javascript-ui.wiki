## Basic component

Components are simply exported functions that pass a class instance that extends the jsUI `Element` class.

```javascript
import {Element} from '../base/element.js';

export function Custom() {
	return new CustomComponent();
}

class CustomComponent extends Element {
	constructor() {
		const element = document.createElement('tag');
		super(element);
		this.element = element;
	}
}
```

By extending `Element`, your component will inherit the standard methods that can be used on any `HTMLElement`. The CSS methods on every other component will be added as well, as `Element` extends the `Style` class, but you can of course add your own methods to your class, to add them for use with your component.

If you need to create more than one element for your component, use [document fragment](https://developer.mozilla.org/en-US/docs/Web/API/DocumentFragment) instead. Look at the built-in [Radio Group component](https://github.com/electrikmilk/jsUI/blob/master/components/RadioGroup.js) for an example.

The element property of your class is always expected to be an `HTMLElement` or `DocumentFragement`.

## Accept child components

To create a component that contains other components (like the [Div component](https://github.com/electrikmilk/jsUI/blob/master/components/Div.js) for example), simply except a `components` argument in your exported function, and pass it to your components class to set it as a `components` property.

```javascript
import {Element} from '../base/element.js';

export function Custom(components) {
	return new CustomComponent(components);
}

class CustomComponent extends Element {
	constructor(components) {
		const element = document.createElement('tag');
		super(element);
		this.element = element;
                this.components = components;
	}
}
```