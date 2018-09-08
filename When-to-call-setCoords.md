Some actions require calling `object.setCoords()` in order to make the control positions recalculate. You should call `object.setCoords()` after actions like these:

- `object.set('left', 123)`, `object.setTop(456)`, etc.
- `object.set('width', 100)`, `object.set('height', 100)`
- `object.set('scaleX', 1.5)`, `object.set('scaleY', 1.5)`
- `object.set('skewX', 20)`, `object.set('skewY', 20)`
- `object.set('padding', 10)`
- `object.set('angle', 45)`
- `object.set('strokeWidth', 12)`
- `object.center()`, `object.centerH()`, `object.centerV()`
- `canvas.zoomToPoint(...)`