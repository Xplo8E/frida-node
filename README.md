# frida-node

[![NPM version][npm-v-image]][npm-link]
[![NPM Downloads][npm-dm-image]][npm-link]


Node.js bindings for [Frida](https://frida.re).

## Depends

- Node.js v20.x LTS (recommended for building from source)
- nvm (Node Version Manager)
- Python 3 (for build tooling)
- Xcode Command Line Tools (macOS)

## Install

Install from binary:

```sh
$ npm install frida
```

Install from source:

```sh
# Activate the frida virtual environment
$ fridaenv

# Use Node.js v20.x LTS (recommended for native module builds)
$ nvm use 20.19.6

# Configure and build
$ ./configure
$ make

# Install dependencies
$ npm install
```

**Important**: If you encounter build errors or need to reconfigure:
- Clean the build directory: `rm -rf build`
- Reconfigure with the correct Node version active: `./configure`
- The build system detects Node from your PATH, so ensure the correct version is active via `nvm use` before configuring

Build for Electron:

```sh
# Activate frida environment and use Node v20.x
$ fridaenv
$ nvm use 20.19.6

# Configure for Electron and build
$ ./configure --with-runtime=electron --with-target=27.0.0
$ make
$ npm install
```

## Examples

* Follow [Setting up the experiment](https://frida.re/docs/functions/) to
  produce a binary.
* Run the binary.
* Take note of the memory address the binary gives you when run.
* Run any of the examples, passing the name of the binary as a parameter, and
  the memory address as another.

(**Note**: only some examples use the memory address)

## Developing

To recompile only the C++ files that have changed, first run the
"Install from source" step above, then simply run `make` again.

### Packaging

```sh
$ ./configure --with-runtime=electron --with-target=27.0.0
$ make prebuild
```

[npm-link]: https://www.npmjs.com/package/frida
[npm-v-image]: https://img.shields.io/npm/v/frida.svg
[npm-dm-image]: https://img.shields.io/npm/dm/frida.svg
