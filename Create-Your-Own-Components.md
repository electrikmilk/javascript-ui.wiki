## Basic component

Components are simply exported functions that pass a class instance that extends the jsUI `Element` class.

```javascript
import {Element} from '../src/element.js';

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

By extending `Element`, your component will inherit the standard methods that can be used on any `HTMLElement`. The CSS methods on every other component will be added as well, as `Element` extends the `Style` class, but you can of course add your own methods to your class to add them for use with your component.

## Multiple element component

If you need to create more than one element for your component, use [document fragment](https://developer.mozilla.org/en-US/docs/Web/API/DocumentFragment) instead.

```javascript
import {Element} from '../src/element.js';

export function Custom() {
	return new CustomComponent();
}

class CustomComponent extends Element {
	constructor(name, options) {
		const element = new DocumentFragment();
		const tag = document.createElement('tag');
		element.append(tag);
                // and so on...
		super(element);
		this.element = element;
	}
}
```

The `element` property of your class is always expected to be an `HTMLElement` or `DocumentFragement`.

## Accept child components

To create a component that contains other components (like the [Div component](https://github.com/electrikmilk/jsUI/blob/master/src/components/Div.js) for example), simply accept a `components` argument to your exported function, then pass it to your component class instance to set it as a `components` property. This will allow other components to be nested inside your component.

```javascript
import {Element} from '../src/element.js';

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