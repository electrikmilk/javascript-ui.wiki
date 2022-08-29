## Styling

To apply styles to a component, simply add the corresponding method using dot notation.

```javascript
Component()
    .propertyMethod()
```

## Arguments

Some components accept arguments, like `Text()`, `Hyperlink()`, `Button()`, etc. accept a text argument as a convenient shorthand to the `text()` method.

```javascript
Hyperlink("Link Text")
    .URL("https://example.com")
```

### Nesting components

The other type of argument is an array of components which means that that component can nest components inside itself.

```javascript
Div([
    Text("Text")
])
```
Resulting HTML:
```html
<div>
    <p>Text</p>
</div>
```