## Basic element

Elements are simply exported functions that pass a class instance that extends the jsUI `Element` class.

```javascript
import {Element} from '../src/element.js';

export function Custom() {
	return new CustomElement();
}

class CustomElement extends Element {
	constructor() {
		const element = document.createElement('tag');
		super(element);
		this.element = element;
	}
}
```

By extending `Element`, your element will inherit the standard methods that can be used on any `HTMLElement`. The CSS methods on every other Element will be added as well, as `Element` extends the `Style` class, but you can of course add your own methods to your class to add them for use with your element.

## Multiple element element

If you need to create a group of elements for your element, use [document fragment](https://developer.mozilla.org/en-US/docs/Web/API/DocumentFragment) instead.

```javascript
import {Element} from '../src/element.js';

export function Custom() {
	return new CustomComponent();
}

class CustomElement extends Element {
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

To create an element that can contain other elements (like the [Div element](https://github.com/electrikmilk/jsUI/blob/master/src/components/Div.js) for example), simply accept a `components` argument to your exported function, then pass it to your element class instance to set it as a `components` property. This will allow other elements to be nested inside your element.

```javascript
import {Element} from '../src/element.js';

export function Custom(components) {
	return new CustomElement(components);
}

class CustomElement extends Element {
	constructor(components) {
		const element = document.createElement('tag');
		super(element);
		this.element = element;
                this.components = components;
	}
}
```