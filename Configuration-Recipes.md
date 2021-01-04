A collection of configuration "recipes" that might come in handy when building with **wmr**.

### Minifying HTML

To minify HTML we can use [rollup-plugin-html-minifier](https://www.npmjs.com/package/rollup-plugin-html-minifier):

`npm i rollup-plugin-html-minifier`

After installing, add it to the config file (`wmr.config.js`).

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

### Importing directories of files

The first step to import multiple files from a directory is to list that directory's contents.
To do this in WMR, we will create a simple Rollup plugin that implements an `ls:` import prefix scheme:

```js
import { promises as fs } from 'fs';
/**
 *  ls(1) plugin for Rollup / WMR
 *  import pages from 'ls:./pages';
 *  console.log(pages); // ['a.md', 'b.md']
 */
export default function lsPlugin() {
  return {
    name: 'ls',
    async resolveId(id, importer) {
      if (!id.startsWith('ls:')) return;
      const r = await this.resolve(id.slice(3), importer);
      if (r) return 'ls:' + r.id;
    },
    async load(id) {
      if (!id.startsWith('ls:')) return;
      this.addWatchFile(id = id.slice(3));
      const files = (await fs.readdir(id)).filter(d => d[0]!='.');
      return `export default ${JSON.stringify(files)}`;
    }
  }
}
```

Then enable the plugin by importing or pasting it into your `wmr.config.js`:

```js
// import the plugin function, or paste it (omitting the `export`):
import lsPlugin from './ls-plugin.js';

export default function (config) {
  // inject the `ls:` plugin into WMR:
  config.plugins.push(lsPlugin());
}
```

Let's assume a folder structure that looks like this:

```
index.js
pages/
  home.js
  about.js
```

Now we can "import" the list of files contained in our `pages` directory from `index.js`:

```js
import files from 'ls:./pages';
console.log(files);  // ['home.js', 'about.js']
```

### Filesystem-based routing / page component loading

Filesystem-based routing can be convenient. WMR doesn't provide this out-of-the-box, but it's relatively easy to implement.

The first step is to set up the `ls:` import prefix plugin from our [previous recipe](#importing-directories-of-files).

With the plugin set up, we can "import" the list of the modules in a `pages/` directory. From there, we can generate a URL for each module using its filename:

```js
import files from 'ls:./pages';

files.map(name => {
  // the module can be dynamically imported like this:
  import(`./pages/${name}`).then(m => { ... });

  // the URL is the module's filename without an extension:
  const url = '/' + name.replace(/\.\w+$/, '');
});

```

This gives us a list of "page" modules, each with a URL and a way to import it.
The final step is to use the [lazy()](https://github.com/preactjs/wmr/tree/master/packages/preact-iso#lazyjs) function from `preact-iso` to generate route components for each module, which automatically import the render component modules the first time they're used:

```js
import { hydrate, lazy, ErrorBoundary, Router } from 'preact-iso';
import files from 'ls:./pages';

// Generate route components for each "page" module:
const routes = files.map(name => {
  const Route = lazy(() => import(`./pages/${name}`));
  const url = '/' + name.replace(/\.\w+$/, '');
  return <Route path={url} />;
});

// Our simple example application:
const App = () => (
  <ErrorBoundary>
    <div id="app">
      <Router>
        {routes}
      </Router>
    </div>
  </ErrorBoundary>
);
hydrate(<App />);
```

That's it! This technique even works with prerendering and hydration - just export a [prerender function](https://github.com/preactjs/wmr/tree/master/packages/preact-iso#prerenderjs) from `preact-iso` at the bottom of the file:

```js
export const prerender = async data => (await import('preact-iso/prerender')).default(<App {...data} />);
```