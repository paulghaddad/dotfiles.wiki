# Webpack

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