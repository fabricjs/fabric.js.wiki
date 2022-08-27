- `new fabric.Canvas('foo')` wraps `<canvas id="foo">` element with a `<div>` one, and adds another (absolutely positioned) canvas element on top of the existing canvas (the one with id="foo"). This only happens for dynamic canvases (`fabric.Canvas`), not static ones (`fabric.StaticCanvas`). Also see [[How fabric canvas layering works]].

- **Object is NOT selectable**: When the clickable area of an object and its controls doesn't match the object's position, you probably need to call `object.setCoords()`. This recalculates the object's coordinates that are used to detect its control positions. See [When to call setCoords](/fabricjs/fabric.js/wiki/When-to-call-setCoords).

- **Wrong position after loading from JSON**: increase `NUM_FRACTION_DIGITS` value
When dealing with serialization, floats can blows up the string size with unnecessary decimals. `NUM_FRACTION_DIGITS` controls the fraction digits in exporting methods (`toObject`, `toSVG`)

- When mouse/touch based multi-selection has the wrong offset on canvas, you can fix it with `canvas.calcOffset()`. This usually happens when the canvas' position in a document is changed _after_ the canvas is initialized (e.g. if there was an image before that was loaded).

- [Object Caching](http://fabricjs.com/fabric-object-caching): Visuals don't update
You might need to mark the object as `dirty`

- **0.5 pixel position offset**
By default, objects have a transparent stroke of width 1 that shift them by 0.5 pixel horizontally and vertically.
Take this under consideration when positioning objects at an exact position.
This is to comply with SVG behavior.
You can always set `strokeWidth` to `0`.

- When trying to change the value in a textbox on mobile, users need to double-tap in the same spot to enter edit mode - otherwise it just moves the textbox.