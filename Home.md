# Starting Out with Golden Paths

Golden Paths are templates for platforms, you use them to get together commonly used frameworks and tools and do away with the busy work of plugging things in. StartOut offers a helpful CLI for collecting and building these templates directly from the command line! To get started, use your favorite Python package manager to install `startout-paths`:

```shell
npm install startout-paths
```

Once the CLI is installed, you'll need to find the [Path](Concepts#path) that you want to use (see ❌[this list for all the Paths officially supported by StartOut!]()). As an example, if you're interested in building a webapp, you might use the `postgresql-express-react` [Path](Concepts#path) like so:

> [!NOTE]
> See ❌[further documentation]() for more complex use of `startout-paths`

```shell
startout-paths postgresql-express-react my-new-webapp
```

After following the interactive process, the [Path](Concepts#path)'s [Starterfile](Concepts#starterfile) will be parsed and executed, then you're ready to start developing your shiny new webapp!

### Security Advisory

> [!WARNING]
> Never execute code that you don't understand! With Golden Paths, simplicity comes at the cost of relatively unmonitored code execution. **Always be sure that you know what scripts are being executed on your computer!** Only use [Path](Concepts#path)s from authors that you trust!