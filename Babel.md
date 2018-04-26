# Babel

## Overview

Babel is a popular javascript transpiler. It enables us to write future versions / variations / abstractions of javascript and babel compiles them to javascript which is compatible with most browsers.

We need to install each babel preset package using npm as a dev dependency for the project we’re using it with.

In web pack’s config object’s module property’s rules array we need to use `babel-loader` on .js files.

In order to configure babel, we need to explicitly mention the `presets` corresponding to the transformations we wish to make in a babel config object.

We can either include this object in a file name `.babelrc` (preferred) or we can refer it to a property babel in `package.json`.

## CLI

To transpile JS code from the command line, use [babel-cli](https://babeljs.io/docs/usage/cli/).

## Presets

* [React](https://babeljs.io/docs/plugins/preset-react/)