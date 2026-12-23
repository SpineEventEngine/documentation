# Welcome to Spine Documentation repository

This repository serves for three purposes:

1. The [Wiki][spine-wiki] provides documentation for developers contributing to the framework, Committers.
2. Gathering issues improving the documentation of the framework and tasks on writing articles at spine.io and other web resources.
3. Storing documentation files that are added as a Hugo module to the [spine.io][spine-repo] repository.

We have a repository for the code of the [spine.io](https://spine.io) site. 
Issues there are for improving the site features. 

Tasks for the content of the [spine.io](https://spine.io) site should belong 
to issues of _this_ repository.

This repository is made to be self-sustainable in terms of editing. 
A fully-fledged Hugo site has been set up for it. All the contents and links 
are working as intended. It allows making changes more convenient for authors.

## Prerequisites

1. JDK 8 (x86_64).
2. [Go][go] `1.27.3` or newer (matches `docs/_preview/go.mod`).
3. [Node.js][nodejs] `22.22.3+`, `24.15.0+`, or `26` and newer.
4. [Hugo Extended][hugo-quick-start] in version `v0.169.0` or higher.
5. [Dart Sass][dart-sass] in version `1.99.0` or higher. On macOS, install it with Homebrew:

   ```shell
   brew install sass/sass/sass
   ```

   Hugo looks for the `sass` executable on `PATH`. When Hugo finds it,
   `hugo env` lists `github.com/sass/dart-sass/...` entries.

## Configuration

1. Install project dependencies from the `docs/_preview` directory by running `npm install`.

## Running the documentation locally

The project has two directories:

* `docs` – contains the documentation files along with all the necessary 
   page JS and images. This directory will be added to
  `SpineEventEngine/SpineEventEngine.github.io` as a Hugo Module.
* `docs/_preview` – contains the setup needed only to run the
   documentation locally.

To build and launch the site on the local server:

```shell
./gradlew :runSite
```

To build the site without running the server:

```shell
./gradlew :buildSite
```

Another way to run the site locally is to follow these steps:

1. Navigate to the `docs/_preview` folder.
2. Install Node dependencies (if you haven't already — see [Configuration](#configuration)):

   ```shell
   npm install
   ```
3. Start the local server with this command:

   ```shell
   hugo server
   ```

If you receive a `permission denied` message, but you are sure that you have 
all the rights to the required repositories, try clearing the cache:

```shell
hugo mod clean --all
```

Then run the `hugo server` again.

## Theme updates

This project uses components, layouts, and styles from the 
[`site-commons`][site-commons] Hugo theme.

Please note that if you update a theme with any critical changes, it must also
be updated in the main `spine.io` site repository.

To get theme updates:

1. Navigate to the `docs/_preview` directory.
2. Clean the module cache:

   ```shell
   hugo mod clean
   ```

3. Update the Hugo Modules:

   ```shell
   hugo mod get -u github.com/SpineEventEngine/site-commons
   ```

4. Get the npm packages that the theme declares:

   ```shell
   hugo mod npm pack
   npm install
   ```

   They are written to `packages/hugoautogen`. Do not list them in `package.json`:
   its own entries take precedence over the versions from the theme.

5. Commit and push changes from `go.mod`, `go.sum`, `package.json`, `package-lock.json`,
   and `packages/hugoautogen`.
   In the `go.sum` file, keep only the two required entries for each theme to avoid file clutter.

## Other documentation modules

This repository is set up as a documentation aggregator.
That means it can pull documentation from other repositories and build 
everything together into one site with the common side-navigation.

### Add a new documentation module

1. Open `docs/hugo.toml`.
2. Add the module to the `module.imports` list.
3. Update `moduleOrder` to control how modules appear in the sidenav.
   By default, all modules are rendered in alphabetical order.

The config example:

```toml
[params]
  # Specifies the order of the sidenav modules.
  moduleOrder = ["framework", "validation", "compiler"]

[module]
  [[module.imports]]
    path = 'github.com/SpineEventEngine/validation/docs'
    disable = false
  [[module.imports]]
    path = 'github.com/SpineEventEngine/framework/docs'
    disable = false
  [[module.imports]]
    path = 'github.com/SpineEventEngine/compiler/docs'
    disable = false
```

Setting `disable = true` temporarily excludes a module from building without 
removing its config.

### Get documentation module updates

1. Navigate to the `docs/_preview` directory.
2. Update the needed module:
   ```shell
   hugo mod get -u github.com/SpineEventEngine/validation/docs
   ```

   or update all the modules recursively (including the `site-commons`):

   ```shell
   hugo mod get -u ./...
   ```

   If this updates `site-commons`, also get its npm packages as described
   in [Theme updates](#theme-updates).

3. Commit and push changes from `go.mod` and `go.sum` files.
4. Get documentation updates to the `SpineEventEngine.github.io` according to the [guide][spine-docs-update].

## Code samples

The code samples used in the framework documentation are added using
the [`embed-code`][embed-code] tool (Go version).

The code resides under the `docs/_code` directory. For instructions on embedding 
the code into the pages, please see the [`EMBEDDING.md`](EMBEDDING.md) file.

Please note that the following part of the script requires an ARM-based Mac.

To embed the code samples, run:

```shell
./gradlew :embedCode
```

To verify that the source code samples embedded into the pages are up-to-date, run:

```shell
./gradlew :checkSamples
```

Both tasks first check out the example submodules under `docs/_code/examples`
that are missing, at the commits this repository pins.

## Product release

To release a new version of Spine documentation, see the [SPINE_RELEASE.md](SPINE_RELEASE.md).

## Authoring

For instructions on adding the content to the documentation, please see
the [`AUTHORING.md`][authoring-guide] file.

## Troubleshooting

1. If you are getting the terminal `prompts disabled error` when trying to get
   theme updates, make sure you have allowed 2FA to do its job. Also, if you have
   authentication issues during submodules update, you can resolve it with this
   command:

   ```shell
   git config --global --add url."git@github.com:".insteadOf "https://github.com/"
   ```

2. If you are getting the `unknown revision upgrade` error when trying to get
   theme updates, clean the module cache:

   ```shell
   hugo mod clean --all
   ```

[go]: https://go.dev/doc/install
[nodejs]: https://nodejs.org/en/download/current
[hugo-quick-start]: https://gohugo.io/getting-started/quick-start/#step-1-install-hugo
[dart-sass]: https://gohugo.io/functions/css/sass/#dart-sass
[site-commons]: https://github.com/SpineEventEngine/site-commons
[embed-code]: https://github.com/SpineEventEngine/embed-code-go
[authoring-guide]: https://github.com/SpineEventEngine/SpineEventEngine.github.io/blob/master/AUTHORING.md
[spine-repo]: https://github.com/SpineEventEngine/SpineEventEngine.github.io
[spine-wiki]: https://github.com/SpineEventEngine/documentation/wiki
[spine-docs-update]: https://github.com/SpineEventEngine/SpineEventEngine.github.io/blob/master/README.md#documentation
