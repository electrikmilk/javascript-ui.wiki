The `view()` function only needs to be called when you are ready to display your UI, you can add as much or as little to the array of component functions before you call it.

### Example

```javascript
let body = [];

let items = ['item 1', 'item 2', 'item 3'];

items.forEach(function(item) {
	body.push(
		Text(item)
			.textColor('red')
	);
});

jsUI.view(body);
```

Output HTML:

```html
<p style="color: red;">item 1</p>
<p style="color: red;">item 2</p>
<p style="color: red;">item 3</p>
```

You can also call the `view()` function more than once to update the UI as needed.