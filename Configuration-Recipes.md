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

Since these files are JavaScript Modules, we can import them too:

```js
import { hydrate, lazy, ErrorBoundary, Router } from 'preact-iso';
import files from 'ls:./pages';

// Generate JSX components for each route:
const routes = files.map(name => {
  const Route = lazy(() => import(`./pages/${name}`));
  const url = '/' + name.replace(/\.\w+$/, ''); // remove extension
  return <Route path={url} />;
});

hydrate(
  <ErrorBoundary>
    <div id="app">
      <Router>
        {routes}
      </Router>
    </div>
  </ErrorBoundary>
);
```