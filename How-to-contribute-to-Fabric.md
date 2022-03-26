## Filing bugs

If you think you found a bug in Fabric file an [issue](https://github.com/fabricjs/fabric.js/issues). Please take the time to search through existing issues that might solve or describe the issue you are facing. This is vital to prevent spamming of maintainers and keep the community in a good state. Make sure you create a minimal and immediate test case, demonstrating the bug, with relevant explanations. It should be extremely **easy** and **fast** for someone to understand your bug and reproduce it. Bug templates can be found within the [bug report form](https://github.com/fabricjs/fabric.js/issues/new?assignees=&labels=&template=bug_report.md). Without these requirements issues shall be closed.

If you're unsure about something, it's best to start a [discussion](https://github.com/fabricjs/fabric.js/discussions) or create a post on [Fabric's google group](groups.google.com/forum/?fromgroups#!forum/fabricjs) where someone might clarify some of the things.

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

- https://github.com/fabric/fabric.js/wiki/Fabric-gotchas

or just general notes:

- [wiki pages](https://github.com/fabric/fabric.js/wiki)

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
npm run build
```

## Testing fabric
Fabric has 2 test suites: 
- `unit` suite testing logic and state
- `visual` suite testing visual outcome against image refs
When fixing bugs or adding new features, it's highly advisable to add a corresponding unit test (under /test/unit, and under corresponding module). Fabric uses [QUnit](http://qunitjs.com/) for unit tests. You can run entire test suite like so (from within Fabric's root directory):

```sh
> npm test
// checkout cmd options
> npm test -- --help
```

## Adding documentation

Fabric uses [JSDoc](http://usejsdoc.org/)-style documentation, right in the code. After adding or updating certain documentation, please open a pull request. You can also add or update a page on Fabric's [github wiki](https://github.com/fabric/fabric.js/wiki).

[Fabric.js file](https://github.com/fabric/fabric.js/blob/master/dist/fabric.js)


---
**Checkout the [CONTRIBUTING Guide](https://github.com/fabricjs/fabric.js/blob/master/CONTRIBUTING.md)**