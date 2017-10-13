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










