This component provides methods of adding conditional rendering logic.

## If

`If` is a simple conditional component.

**Example:**

```javascript
// ...
Div([
    If(variable, [
        Paragraph("Hey! 'variable' evaluates to true :)")
    ]),
]),
// ...
```

You can add `Else` and `ElseIf` methods to chain conditional logic.

**Example:**

```javascript
// ...
Div([
    If(variable, [
        Paragraph("Hey! 'variable' evaluates to true :)")
    ]).Else([
        Paragraph("Hey! 'variable' evaluates to false :(")
    ])
]),
// ...
```

```javascript
// ...
Div([
    If(variable, [
        Paragraph("Hey! 'variable' evaluates to true :)")
    ]).ElseIf(variable === "hello, world!", [
        Paragraph("Hey! 'variable' evaluates to false :(")
    ])
]),
// ...
```

## Switch

**Example:**

```javascript
// ...
Div([
    Switch(n)
        .Case(1, [
            // ...
        ])
        // ...
        .Default([
            // ...
        ])
    .EndSwitch()
]),
// ...
```

## For Each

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

## Device

`Device` is an object with the following methods

- `Mobile(components)`
- `NotMobile(components)`
- `Small(components)`
- `Medium(components)`
- `Large(components)`

```
Device.Mobile([
    Paragraph("Hello, Mobile User :)")
])
```