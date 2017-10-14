# Wiki for karma-jawr
## Introduction
`karma-jawr` is built as a karma plugin for helping setup traditional java web archive project integrated with `jawr`.

## Background
When you are using server-side render solution with the last generation java-web way.
You might listen or using [jawr](https://j-a-w-r.github.io/) as your project web resources bundle solution.

But we are facing a large number of challenges for setup frontend side unittests.

- How can we using mocha, chai and other popular javascript test framework, assert framework, mockup framework in these kind of java web project?
- How can we using karma and karma series plugin to help make unit test flow standardize?
- How to integrate with CI?
- Is there a existing tool helping parsing `jawr` configs (properties file or spring context xml file)?
- What js/css files should I load in a `spec.js` file for unit test?
- What if I using `jawr` + `spring-locale resolver` to generate locale message js file in global level?

## Concert
- To help parsing `jawr.properties` file in javascript way.
- To let this kind of java based web project write front end unittest in a graceful way.
- Integration with karma, provide a solution which can easily setup test flow: writing, test executing, report generation, code coverage calculating...etc

## Design

Please refer to below draft flow graph.


1. Parse `jawr.properties` files and calculating `id` in properties files and absolute resource file mappings.

2. Generating temp index.js files for using `id` to require all the flatten mappings in `jawr.properties`.
For example:
There is a jawr.properties file:

```properties
# JAWR Global Bundle Names Definitions
jawr.js.bundle.names=i18n, extJs, home
jawr.css.bundle.names=extCss
# JAWR Bundle Definitions
jawr.js.bundle.extJs.id=/jsBundles/extJs.js
jawr.js.bundle.extJs.composite=true
jawr.js.bundle.extJs.child.names=\
  extDebug,\
  extProd
## ExtJS Debug Source
jawr.js.bundle.extDebug.debugonly=true
jawr.js.bundle.extDebug.mappings=/js/vendor/ext/ext-base-debug.js, /js/vendor/ext/ext-all-debug-w-comments.js
## ExtJS Prod Source
jawr.js.bundle.extProd.debugnever=true
jawr.js.bundle.extProd.mappings=/js/vendor/ext/ext-base.js, /js/vendor/ext/ext-all.js
## ExtJS CSS Source
jawr.css.bundle.extCss.id=/cssBundles/ext.css
jawr.css.bundle.extCss.mappings=/css/vendor/ext/ext-all.css
## Home Page Application JS Bundles
jawr.js.bundle.home.id=/jsBundles/home.js
jawr.js.bundle.home.composite=true
jawr.js.bundle.home.child.names=homeStore, homeUi, homeImpl
### Home Store
jawr.js.bundle.homeStore.mappings=/js/home/datastore/**
### Home Ui
jawr.js.bundle.homeUi.mappings=/js/home/ui/**
jawr.js.bundle.homeUi.dependencies=homeStore
### Home Impl
jawr.js.bundle.homeImpl.mappings=/js/home/impl/**
jawr.js.bundle.homeImpl.dependencies=homeUi
```



It will generate with named `index.js` files so that you can integrate with your customize preprocessor like `karma-webpack`, `karma-browserify` ...

`build/jsBundles/home.js/index.js`
```javascript
require('../../../../../main/webapp/js/home/datastore/home.base.datastore.js');
require('../../../../../main/webapp/js/home/ui/home.ui.js');
require('../../../../../main/webapp/js/home/impl/home.impl.js');
require('../../i18n.properties.js');
```

You can require using `id` key word, `karma-jawr` will help analysis and generate real require mappings helping you require the flatten mapping files.
`home.spec.js`

```javascript
require('@/jsBundles/extJs.js/');
require('@/jsBundles/home.js/');

describe('ext', function() {

  before(function() {
    Ext.onReady(function() {
      Ext.QuickTips.init();
      new agile.example.app.Home({
        renderTo: Ext.getBody()
      });
    });
  });

  it('# check extjs is loaded', function() {
    var expectExtVersion = '3.3.1';
    expect(Ext.version).to.eq(expectExtVersion);
  });

  it('# expect home ui is rendered', function() {
    expect(Ext.getCmp('app.home')).not.to.eq(undefined);
  });


});

```




