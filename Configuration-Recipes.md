A collection of configuration "recipes" that might come in handy when building with **wmr**.

### Minifying HTML

To minify HTML we can use [rollup-plugin-html-minifier](https://www.npmjs.com/package/rollup-plugin-html-minifier).

```sh
yarn add rollup-plugin-html-minifier
## or
npm i --save rollup-plugin-html-minifier
```

After we've installed this package we can add it to the config file (`wmr.config.js`).

```js
import htmlMinifier from 'rollup-plugin-html-minifier';

export function build({ plugins }) {
	plugins.push(
		htmlMinifier({
			// any options here
		})
	);
}
```
