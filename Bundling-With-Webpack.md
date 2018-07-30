## Why Bundling ?

Problems    | Solutions
----------- | ------------
Script load time is high. | No Global Required
Need to Attach all file by checking their dependencies. | Source order independency
All scripts are loading and executing at same time. | Dynamic module loading when it required
Creating Global Variable if we are using AMD or UMD Module Formate | Script loading and execution time reduced
Browser can only load 6 files at a time | No much files to load


## What it is ?
Bundling is a technology that create one a file(bundle.js or custom_file_name.js) by combining all required assets (js,css,images,etc). In addition it also reduce the file size with concepts of uglify, tree shaking, etc.

It includes :
* Module Formats
* Tools to bundle
* Transpilers
* Libraries and plugins

## Module Formats

###### 1. Commonjs

```javascript
//    filename: foo.js
var $ = require('jquery');
var _ = require('underscore');
//    methods
function a(){};    //    private because it's omitted from module.exports (see below)
function b(){};    //    public because it's defined in module.exports
function c(){};    //    public because it's defined in module.exports
//    exposed public methods
module.exports = {
    b: b,
    c: c
};
```

###### 2. AMD

```javascript
//    filename: foo.js
define(['jquery', 'underscore'], function ($, _) {
    //    methods
    function a(){};    //    private because it's not returned (see below)
    function b(){};    //    public because it's returned
    function c(){};    //    public because it's returned

    //    exposed public methods
    return {
        b: b,
        c: c
    }
});
```

###### 3. UMD

```javascript
(function (root, factory) {
    if (typeof define === 'function' && define.amd) {
        // AMD
        define(['jquery', 'underscore'], factory);
    } else if (typeof exports === 'object') {
        // Node, CommonJS-like
        module.exports = factory(require('jquery'), require('underscore'));
    } else {
        // Browser globals (root is window)
        root.returnExports = factory(root.jQuery, root._);
    }
}(this, function ($, _) {         
  //    methods
    function a(){};    //    private because it's not returned (see below)
    function b(){};    //    public because it's returned
    function c(){};    //    public because it's returned

    //    exposed public methods
    return {
        b: b,
        c: c
    }
}));

```

###### 4. ES6

```javascript
//    filename: foo.js
Import {$,jQuery} from ‘jquery’;
Import {_} from ‘underscore’;
//    methods
export function a(){};    //    private because it's omitted from module.exports (see below)
export function b(){};    //    public because it's defined in module.exports
export function c(){};    //    public because it's defined in module.exports
```

## Tools to bundle

1. ###### Browserify
> Browserify allows us to use node.js style modules in the browser. We define dependencies and then Browserify bundles it all up into a single neat and tidy JavaScript file.
1. ###### JSPM
1. ###### Webpack
1. ###### RollUp
1. ###### Brunch/Broccoli
1. ###### Sprockets
1. ###### Build your own with gulp and grunt

## Transpilers

1. ###### Babel for es6
1. ###### CoffeeScript
1. ###### Typescript
