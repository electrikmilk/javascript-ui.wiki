## Apply to `<body>`

If you want to apply a style to the document `<body>` tag, simply add style methods to the `view()` function.

```javascript
jsUI.view([
    // ...
]).font('system')
```

## Apply to elements

If you want to apply a style to every instance of an element like you would in CSS, but using the CSS methods, use the `globalStyle()` function.

```javascript
jsUI.globalStyle('input, textarea')
	.rounded('5px')
	.border('#c7c7c7', '2px')
	.paddings(['8px', '5px'])
	.font('system');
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