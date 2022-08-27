## Apply to `<body>`

If you want to apply a style to the `<body>`, simply add style methods to the `view()` function.

```javascript
jsUI.view([
    // ...
]).font('system')
```

## Apply to elements

If you want to apply a style to every instance of an element like you would in CSS, use the `styleElement()` function.

```javascript
jsUI.styleElement('input')
	.rounded('5px')
	.border('#c7c7c7', '2px')
	.paddings(['8px', '5px'])
	.font('system')
	.apply();
```

## Custom CSS

If you need to drill in further and apply your own custom CSS globally use the `addCSS()` function.

```javascript
jsUI.addCSS({
	'selector': {
		'property': 'value'
	}
});
```