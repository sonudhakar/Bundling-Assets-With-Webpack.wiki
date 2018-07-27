## Why Bundling ?

Problems    | Solutions
----------- | ------------
Script load time is high. | No Global Required
Need to Attach all file by checking their dependencies. | Source order dependency
All scripts are loading and executing at same time. | Dynamic module loading when it required
Creating Global Variable if we are using AMD or UMD Module Formate | Script loading and execution time reduced


## What it is ?
Bundling is a technology that create one a file(bundle.js or custom_file_name.js) by combining all required assets (js,css,images,etc).

It includes :
* Module Formats
* Tools to bundle
* Transpilers
* Libraries and plugins

## Module Formats
1. CommonJs
1. AMD
1. UMD
1. ES6 Modules

## Commonjs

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
