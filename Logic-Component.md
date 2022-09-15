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
    If.DeviceMobile([
        Paragraph("Hello, Mobile User :)")
    ])
]),
// ...
```