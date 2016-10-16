```javascript

var webpack = require('webpack');

module.exports = [{
    name: 'js',
    entry: {
        app: './angular/src/main.js',
        vendor: [
            'angular',
            'angular-animate',
            'angular-aria',
            'angular-messages',
            'angular-route',
            'angular-sanitize',
            'moment'
        ]
    },

    devtool: "source-map",

    module: {
        loaders: [
            // { test: /\.js$/, loader: 'ng-annotate' },
            // loaders: ['style', 'css?sourceMap', 'autoprefixer', 'sass?sourceMap']
            { test: /\.scss$/, loader: 'style!css?sourceMap!sass?sourceMap'},
            { test: /\.(png|jpg)$/, loader: 'url-loader?limit=10240'}
        ]
    },

    output: {
        path: __dirname + '/angular/dist',
        filename: 'app.js'
    },

    plugins: [
        // new webpack.optimize.CommonsChunkPlugin("vendor", "vendor.js"),
        new webpack.ProvidePlugin({
            $: "jquery",
            jQuery: "jquery",
            "window.jQuery": "jquery",
            "window.moment": "moment"
        })
    ]
}];
```