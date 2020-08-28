## Filing bugs

If you think you found a bug in Fabric, please [create a jsfiddle](http://jsfiddle.net) with a minimal test case, demonstrating the bug.
In jsfiddle please link to the latest version of [Fabric.js file] - add the url to external resources (please use "rawgithub.com/" instead of "raw.github.com/". [Why?](https://rawgithub.com/)).
You can then [create an issue](https://github.com/kangax/fabric.js/issues/new) with the link to jsfiddle. If you're unsure about something, it's best to create a post on [Fabric's google group](groups.google.com/forum/?fromgroups#!forum/fabricjs) where someone might clarify some of the things.

## Patching a bug or adding feature

If you're definitely certain about a bug or feature, please open a pull request (see ["Using pull requests"](https://help.github.com/articles/using-pull-requests/)) with a fix/addition.

### For any new features, please account for:

1. JSON serialization
1. SVG import
1. SVG export

For example, let's say you wish to add another property to fabric.Text. This means that this new property needs to be present in at least fabric.Text#toObject, fabric.Text#toJSON outputs, and possibly in fabric.Text#toSVG output, as well as be accounted for in fabric.Text.fromElement (if there's analogous SVG feature).

## Architecture and gotchas

Before filing a bug or adding a patch, you might want to get familiar with Fabric's architecture:

- http://www.slideshare.net/kangax/fabric-falsy-values-8067834
- http://www.slideshare.net/kangax/fabricjs-building-acanvaslibrarybk
- https://github.com/kangax/fabric.js/wiki/How-fabric-canvas-layering-works

gotchas:

- https://github.com/kangax/fabric.js/wiki/Fabric-gotchas

or just general notes:

- [wiki pages](https://github.com/kangax/fabric.js/wiki)

## Code style, notes

- 2 spaces, no tabs
- semicolons required
- explicit blocks
- camelCase
- `fabric.document`/`fabric.window` (not just `document`/`window`)

## Documentation

Fabric uses [JSDoc 3](http://usejsdoc.org/) for documentation. An example of documenting a method:
```js
/**
 * Capitalizes a string
 * @memberOf fabric.util.string
 * @param {String} string String to capitalize
 * @return {String} Capitalized version of a string
 */
function capitalize(string) {
  return string.charAt(0).toUpperCase() + string.slice(1).toLowerCase();
}
```

## Building fabric

1. [Install Node.js](https://github.com/joyent/node/wiki/Installation)
2. Build distribution file
```sh
node build.js modules=ALL exclude=gestures
```

## Testing fabric
When fixing bugs or adding new features, it's highly advisable to add a corresponding unit test (under /test/unit, and under corresponding module). Fabric uses [QUnit](http://qunitjs.com/) for unit tests. You can run entire test suite like so (from within Fabric's root directory):

```sh
> npm test
```

You can run specific tests like so:

```sh
>  npm test -- --filter fabric.util.animate
```

## Adding documentation

Fabric uses [JSDoc](http://usejsdoc.org/)-style documentation, right in the code. After adding or updating certain documentation, please open a pull request. You can also add or update a page on Fabric's [github wiki](https://github.com/kangax/fabric.js/wiki).

[Fabric.js file]: https://github.com/kangax/fabric.js/blob/master/dist/fabric.js