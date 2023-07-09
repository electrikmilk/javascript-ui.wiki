## For

The `For()` method on the `Repeat` object takes an object and a callback which is provided with the key and value of each item in the object and is expected to return an array of elements.

```javascript
const items = {
    "Key1": "Value1",
    "Key2": "Value2",
    "Key3": "Value3"
};

// ...
Repeat.For(items, (key, value) => {
    return [
        Paragraph(`(${key}) ${value}`)
    ]
}),
// ...
```

## Each

The `Each()` method on the `Repeat` object takes an array and a callback which is provided with the value of each item in the array and is expected to return an array of elements.

```javascript
const items = ["Item 1", "Item 2", "Item 3", "Item 4", "Item 5"];

// ...
Repeat.Each(items, (item, index) => {
    return [Paragraph("Item " + (index + 1))];
}),
// ...
```