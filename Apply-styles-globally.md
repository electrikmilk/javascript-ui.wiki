## Apply to `<body>`

If you want to apply a style to the document `<body>` tag, simply add style methods to the `view()` or `router()` function.

```javascript
jsUI.view([
    // ...
]).font('system')

// or router

jsUI.router([
    // ...
]).font('system')
```

## Apply to elements

If you want to apply styles to every instance of a component like you would in CSS, but using the style methods, use the `globalStyle()` function.

```javascript
jsUI.globalStyle('input, textarea')
	.rounded('5px')
	.border('#c7c7c7', '2px')
	.paddings(['8px', '5px'])
	.font('system');
```

## State Selectors

You can apply effects like `:hover`, `:active`, and `:focus` using the helper methods. This can be chained along with methods that define the initial style.

```javascript
jsUI.globalStyle('input, textarea')
    .border('gray','2px')
    .hover((e) => e
        .borderColor('darkgray)
    )
    .rounded('5px');
```

## Repurpose components

You can also create custom components that return a customized version of another component.

`CustomButton.js`:
```javascript
import {Button} from 'javascript-ui';

export function CustomButton(label) {
    return Button(label)
    	       .rounded('5px')
	       .border('#c7c7c7', '2px')
	       .paddings(['8px', '5px'])
	       .font('system')
	       .onClick( () => {
	           // do something...
	       });
}
```

`index.js`:
```javascript
import * as jsUI from 'javascript-ui';
import {CustomButton} from 'CustomButton.js'

window.onload = () => {
	jsUI.view([
            CustomButton('Button Text')
            // ...
        ])
};
```