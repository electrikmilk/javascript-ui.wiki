This component provides methods of adding conditional rendering logic.

## If

`If` is an object with the following methods

- `True(condition, components)`
- `False(condition, components)`
- `DeviceMobile(components)`
- `DeviceNotMobile(components)`
- `DeviceSmall(components)`
- `DeviceMedium(components)`
- `DeviceLarge(components)`

**Example:**

```javascript
// ...
Div([
    If.True((variable === true), [
        Paragraph("Hey! 'variable' evaluates to true :)")
    ]),
    If.DeviceMobile([
        Paragraph("Hello, Mobile User :)")
    ])
]),
// ...
```

You can add `else` and `elseif` to `.True(...)` and `.False(...)`.

**Example:**

```javascript
// ...
Div([
    If.True((variable === true), [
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
    If.True((variable === true), [
        Paragraph("Hey! 'variable' evaluates to true :)")
    ]).ElseIf((variable === false), [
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