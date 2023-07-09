## For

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

```javascript
const items = ["Item 1", "Item 2", "Item 3", "Item 4", "Item 5"];

// ...
Repeat.Each(items, (item, index) => {
    return [Paragraph("Item " + (index + 1))];
}),
// ...
```