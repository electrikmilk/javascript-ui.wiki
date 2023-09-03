## ForEach

The `ForEach()` method on the `Repeat` object takes an object or array and a callback which is provided with the value and the key of each item in the object or array and is expected to return an array of elements.

```javascript
const items = {
    "Key1": "Value1",
    "Key2": "Value2",
    "Key3": "Value3"
};

// ...
ForEach(items, (value, key, index) => {
    return [
        Paragraph(`${index} - ${key}: ${value}`)
    ]
}),
// ...
```

```javascript
const items = ["Item 1", "Item 2", "Item 3", "Item 4", "Item 5"];

// ...
ForEach(items, (value, key, index) => {
    return [Paragraph("Item " + (index + 1))];
}),
// ...
```