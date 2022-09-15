## If

`If` is an object with the following methods

- `DeviceMobile()`
- `DeviceNotMobile()`
- `DeviceSmall()`
- `DeviceMedium()`
- `DeviceLarge()`

**Example:**

```javascript
// ...
Div([
    If.DeviceMobile([
        Paragraph("Hello, Mobile User :)")
    ])
]),
// ...
```