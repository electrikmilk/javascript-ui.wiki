You can easily reference an element without needing to worry about its selector (which wouldn't give back the element instance).

Add a reference to any element:

```javascript
Element()
    .ref("myReference")
```

Get it later using the `ref()` function.

```javascript
// ...
ref("myReference"); // returns element instance.
// ...
```