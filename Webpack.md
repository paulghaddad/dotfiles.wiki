# Webpack

## Overview

Webpack is a module bundler that helps us make production and development transformations to the code we write. The reason for it to exist is that web developers shouldn’t have to transform code every time they want to test or deploy it. These transformations include but are not limited to: bundling js, bundling css, minification and uglification, jsx to js, sass/less to css, et cetera.

Webpack needs the entry point for the main javascript files. It has a modules property that we use to specify all loaders (rules) that need to make a transformation on the code. It has a plugins property which specifies plugins like html-webpack-config’s object in its array. It needs the template and filename in the output distribution folder.

Webpack loaders allow us to preprocess files (like css, et cetera) as we require them into the root js file.

The code that pieces the above together is fairly simple.

While using webpack-dev-server to run a web server locally, any changes we make do not cause webpack to compile our bundle to the dist folder. However, it dynamically updates quickly because webpack saves the changes in a cache that is meant to refresh quickly rather than compiling a build bundle every time a change is made.

At its core, a Webpack file is simply a module export:

```
// In webpack.config.js
module.exports = {}
```

There are four items to understand with Webpack:

## 1. Defining an entry point that points to the starting JS file of our application:

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
}
```

## 2. Define transformations you want performed. 

Inside the `module.rules` property, simply add an entry to the array that performs a test, and if the test matches, perform the transformation on those files. The transformation will be done by a separate npm package.

```
// In webpack.config.js
module.exports = {
  entry: [
    './app/index.js'
  ],
  module: {
    rules: [
        { test: /\.coffee$/, use: "coffee-loader" }
    ]
  },
}
```

## 3. Define the output file

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
  module: {
    rules: [
      { test: /\.coffee$/, use: "coffee-loader" }
    ]
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'index_bundle.js'
  }
}
```

## 4. Define any plugins to use.

For example, `HtmlWebpackPlugin` solves the common problem of copying changes to the `index.html` file in the `src` directory to the `index.html` file in the `dist` directory.

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
  module: {
    rules: [
      { test: /\.coffee$/, use: "coffee-loader" }
    ]
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'index_bundle.js'
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: 'app/index.html'
    })
  ]
}
```

## Mode

Finally, Webpack 4 allows you to specify the `mode`, `development` or `production`, that this configuration is designed for.

```
// In webpack.config.js
module.exports = {
  entry: './app/index.js',
  module: {
    rules: [
      { test: /\.coffee$/, use: "coffee-loader" }
    ]
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'index_bundle.js'
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: 'app/index.html'
    })
  ],
  mode: "development"
}
```

## Resources

* [Concepts](https://webpack.js.org/concepts/)