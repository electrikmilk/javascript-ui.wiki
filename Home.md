Welcome to the jsUI wiki!

## Getting Started

Install via NPM:

```console
npm i javascript-ui
```

Import and start with the `view()` function.

```javascript
import * as jsUI from 'javascript-ui';

jsUI.view([
	// components...
]);
```

To use the built-in components, simply import them.

```javascript
import {Section, Text} from 'javascript-ui';
```

## Set Accent and Icon

jsUI has built-in functions to apply an accent color to the outlines, selection highlighting, and text cursor. It also has a function to apply an icon to the `apple-touch-icon` and `icon` `<link>` tags. The idea with jsUI, is that you touch as little CSS and HTML as possible.

```javascript
jsUI.accentColor('#924ff0');
jsUI.icon('icon.png');
```

## Minimum HTML

This is the minimum HTML required for a jsUI app:

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Initial Title</title>

	<!-- Import jsUI -->
</head>
<body>

</body>
</html>
```