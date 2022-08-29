## Apply to `<body>`

If you want to apply a style to the document `<body>` tag, simply add style methods to the `view()` function.

```javascript
jsUI.view([
    // ...
]).font('system')
```

## Apply to elements

If you want to apply styles to every instance of a component like you would in CSS, but using the style methods, use the `globalStyle()` function.

```javascript
jsUI.globalStyle('input, textarea')
	.rounded('5px')
	.border('#c7c7c7', '2px')
	.paddings(['8px', '5px'])
	.font('system');
```

## State Selectors

You can apply effects like `:hover`, `:active`, and `:focus` using the helper methods. This can be chained along with methods that define the initial style.

```javascript
jsUI.globalStyle('input, textarea')
    .border('gray','2px')
    .hover((e) => e
        .borderColor('darkgray)
    )
    .disableResize()
```

## Custom CSS

If you need to drill in further and apply your own raw CSS to the page, use the `addCSS()` function.

```javascript
jsUI.addCSS({
	'selector': {
		'property': 'value'
	}
});
```