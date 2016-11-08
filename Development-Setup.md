# Dev server and hot reloading

## Webpack

We use a webpack configuration with

- [elm-webpack-loader](https://github.com/rtfeldman/elm-webpack-loader)
- [webpack-dev-server](https://webpack.github.io/docs/webpack-dev-server.html)
- [elm-hot-reloader](https://github.com/fluxxu/elm-hot-loader)

Start webpack and the server with:
```sh
> npm run dev
```

## Optional: Colorized compiler messages

The Elm compiler is able to produce helpfully colorized error messages. Unfortunately these colors won't make it through webpack and elm-webpack-loader. As a workaround we can optionally use modd alongside with webpack. A configuration file `modd.conf` is included in this PR.

With `modd` and `unbuffer` installed colorful compiler messages can be shown by running:
```sh
> modd
```

Installation links for these tools:
- [`modd`](https://github.com/cortesi/modd)
- `unbuffer`, part of [Expect](https://www.nist.gov/services-resources/software/expect): [Linux](http://unix.stackexchange.com/a/25375), [OSX](http://apple.stackexchange.com/questions/193138/to-install-unbuffer-in-osx)
